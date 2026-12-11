# Architecture

The API is a single Go binary (`cmd/auction`) organized in layers. Dependencies point inward: controllers call use cases, use cases depend on entity-level repository interfaces, and the MongoDB repositories implement those interfaces. `main.go` wires everything together.

## Layers

| Layer | Package(s) | Responsibility |
|---|---|---|
| Entry point | `cmd/auction` | Loads `cmd/auction/.env`, connects to MongoDB, builds repositories, use cases and controllers, registers Gin routes on `:8080`. |
| HTTP adapters | `internal/infra/api/web/controller/*`, `internal/infra/api/web/validation` | Bind and validate JSON/path/query input, call use cases, map `InternalError` to `RestErr` responses. |
| Use cases | `internal/usecase/auction_usecase`, `bid_usecase`, `user_usecase` | Application logic and input/output DTOs. The bid use case owns the batching goroutine. |
| Entities | `internal/entity/auction_entity`, `bid_entity`, `user_entity` | Domain types, creation/validation rules and repository interfaces. |
| Persistence adapters | `internal/infra/database/auction`, `bid`, `user` | MongoDB repositories (`auctions`, `bids`, `users` collections). The auction repository owns the auto-close goroutine. |
| Configuration | `configuration/database/mongodb`, `logger`, `rest_err` | MongoDB connection, zap logger, HTTP error format. |

```mermaid
flowchart TB
    main[cmd/auction/main.go] --> ctrl
    subgraph infra_api [internal/infra/api/web]
        ctrl[AuctionController / BidController / UserController]
    end
    subgraph usecase [internal/usecase]
        auc[AuctionUseCase]
        bidu[BidUseCase<br/>batching goroutine]
        useru[UserUseCase]
    end
    subgraph entity [internal/entity]
        ifaces[Repository interfaces<br/>Auction, Bid, User]
    end
    subgraph infra_db [internal/infra/database]
        ar[AuctionRepository<br/>auto-close goroutine]
        br[BidRepository]
        ur[UserRepository]
    end
    ctrl --> auc & bidu & useru
    auc & bidu & useru --> ifaces
    ar & br & ur -. implement .-> ifaces
    br --> ar
    ar & br & ur --> mongo[(MongoDB)]
```

## Bid flow (batched inserts)

`POST /bid` does not write to MongoDB directly. The bid use case validates the bid, pushes it into a buffered channel and returns `201`. A goroutine started in `NewBidUseCase` collects bids and calls `BidRepository.CreateBid` when either `MAX_BATCH_SIZE` bids are queued or the `BATCH_INSERT_INTERVAL` timer fires.

`BidRepository.CreateBid` processes each bid of the batch in its own goroutine (joined with a `WaitGroup`). For each auction it caches the status and the bidding end time (`auction timestamp + AUCTION_INTERVAL`) in mutex-protected maps, so later bids for the same auction skip the `auctions` lookup. Bids for completed auctions or received after the end time are discarded.

```mermaid
sequenceDiagram
    participant C as Client
    participant BC as BidController
    participant BU as BidUseCase
    participant G as Batch goroutine
    participant BR as BidRepository
    participant DB as MongoDB

    C->>BC: POST /bid
    BC->>BU: CreateBid(dto)
    BU->>BU: validate UUIDs and amount
    BU->>G: bidChannel <- bid
    BC-->>C: 201 Created
    alt batch full (MAX_BATCH_SIZE) or timer (BATCH_INSERT_INTERVAL)
        G->>BR: CreateBid(batch)
        par one goroutine per bid
            BR->>DB: FindAuctionById (first time per auction)
            BR->>BR: reject if completed or past end time
            BR->>DB: InsertOne(bid)
        end
    end
```

## Automatic auction closing

`NewAuctionRepository` starts `autoCloseExpiredAuctions`, a goroutine driven by a 5-second ticker. On each tick it runs a single `UpdateMany` on the `auctions` collection that sets `status = 1` (completed) for every active auction whose `timestamp` is older than `now - AUCTION_DURATION`.

```mermaid
flowchart LR
    T[ticker every 5s] --> Q{status = active AND<br/>timestamp < now - AUCTION_DURATION}
    Q -->|match| U[UpdateMany: status = completed]
```

`AUCTION_INTERVAL` (bid acceptance window, checked by the bid repository) and `AUCTION_DURATION` (when the auction is marked completed) are independent settings.

## Data model (MongoDB)

| Collection | Fields |
|---|---|
| `auctions` | `_id` (UUID), `product_name`, `category`, `description`, `condition`, `status` (0 active, 1 completed), `timestamp` (Unix seconds) |
| `bids` | `_id` (UUID), `user_id`, `auction_id`, `amount`, `timestamp` (Unix seconds) |
| `users` | `_id` (UUID), `name` |

## Error handling

Domain and repository code return `*internal_error.InternalError` (`bad_request`, `not_found`, `internal_server_error`). Controllers convert them with `rest_err.ConvertError` into `{"message", "err", "code", "causes"}` responses with the matching HTTP status.
