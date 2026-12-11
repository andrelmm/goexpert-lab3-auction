# Auction System in Go

![Go](https://img.shields.io/badge/Go-1.20-00ADD8?logo=go&logoColor=white) ![Gin](https://img.shields.io/badge/Gin-1.9-008ECF?logo=gin&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-driver_1.14-47A248?logo=mongodb&logoColor=white) ![Docker Compose](https://img.shields.io/badge/Docker_Compose-ready-2496ED?logo=docker&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

An auction REST API written in Go with Gin and MongoDB. Users can create auctions, place bids and query the winning bid. Bids are buffered and persisted in batches by concurrent goroutines, and a background routine automatically closes auctions once their duration expires. Lab 3 of the Go Expert course by Full Cycle; the challenge was to add the automatic auction-closing goroutine to the course's base auction project.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [License](#license)

## Features

- Create auctions and query them by ID or by status/category
- Place bids; bids are queued and inserted in batches (by size or by time interval)
- Bids are rejected when the auction is completed or its bidding window (`AUCTION_INTERVAL`) has passed
- Background goroutine that runs every 5 seconds and marks auctions older than `AUCTION_DURATION` as completed
- Query the winning (highest) bid of an auction
- Look up users by ID
- Request validation with translated error messages and a uniform JSON error format

## Tech Stack

- Go 1.20
- [Gin](https://github.com/gin-gonic/gin) (HTTP), [go-playground/validator](https://github.com/go-playground/validator) (request validation)
- MongoDB with the official Go driver
- [zap](https://github.com/uber-go/zap) (structured logging), [godotenv](https://github.com/joho/godotenv) (configuration)
- Docker / Docker Compose

## Architecture

The code follows a layered (clean architecture style) layout: entities, use cases, and infrastructure adapters for HTTP and MongoDB.

```mermaid
flowchart LR
    client([Client]) --> ctrl[Gin controllers<br/>internal/infra/api]
    ctrl --> uc[Use cases<br/>internal/usecase]
    uc --> ent[Entities + repository interfaces<br/>internal/entity]
    repo[MongoDB repositories<br/>internal/infra/database] -. implements .-> ent
    repo --> db[(MongoDB)]
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the bid batching and auction-closing flows.

## Getting Started

### Prerequisites

- Docker and Docker Compose
- Go 1.20+ (only to run the API outside Docker)

### Configuration

The application loads `cmd/auction/.env` at startup (path relative to the working directory) and exits if the file is missing. Docker Compose also reads this file for both containers. Create it from the example:

```bash
cp cmd/auction/.env.example cmd/auction/.env
```

| Variable | Description | Default in code | Value in `.env.example` |
|---|---|---|---|
| `MONGODB_URL` | MongoDB connection string | - | `mongodb://admin:admin@mongodb:27017/auctions?authSource=admin` |
| `MONGODB_DB` | Database name | - | `auctions` |
| `AUCTION_INTERVAL` | Bidding window after the auction is created; later bids are discarded | `5m` | `20s` |
| `AUCTION_DURATION` | Age after which the background job marks an auction as completed | `30m` | `30s` |
| `MAX_BATCH_SIZE` | Number of queued bids that triggers a batch insert | `5` | `4` |
| `BATCH_INSERT_INTERVAL` | Maximum time queued bids wait before being inserted | `3m` | `20s` |
| `MONGO_INITDB_ROOT_USERNAME` | Root user created by the MongoDB container | - | `admin` |
| `MONGO_INITDB_ROOT_PASSWORD` | Root password created by the MongoDB container | - | `admin` |

Durations use Go syntax (`30s`, `5m`, `1h`).

### Running

With Docker Compose:

```bash
cp cmd/auction/.env.example cmd/auction/.env
docker compose up --build -d
```

The API is available at `http://localhost:8080` and MongoDB at `localhost:27017`.

Locally with Go (MongoDB in Docker). Run from the repository root so `cmd/auction/.env` is found; variables already set in the shell take precedence over the file:

```bash
cp cmd/auction/.env.example cmd/auction/.env
docker compose up -d mongodb
MONGODB_URL="mongodb://admin:admin@localhost:27017/auctions?authSource=admin" go run ./cmd/auction
```

### Running tests

`internal/infra/database/auction/create_auction_test.go` checks that expired auctions are closed. It connects to MongoDB at the host `mongodb`, so run it inside the app container:

```bash
docker compose exec app go test ./...
```

## Usage

| Method | Path | Description | Success |
|---|---|---|---|
| `POST` | `/auction` | Create an auction | `201` (no body) |
| `GET` | `/auction?status=&category=&productName=` | List auctions | `200` |
| `GET` | `/auction/:auctionId` | Get an auction by ID (UUID) | `200` |
| `GET` | `/auction/winner/:auctionId` | Get an auction and its highest bid | `200` |
| `POST` | `/bid` | Place a bid (queued, inserted in batches) | `201` (no body) |
| `GET` | `/bid/:auctionId` | List bids of an auction | `200` |
| `GET` | `/user/:userId` | Get a user by ID (UUID) | `200` |

Field rules and values:

- `POST /auction`: `product_name` (at least 2 characters), `category` (at least 3), `description` (10 to 200), `condition` (`0`, `1` or `2`)
- `POST /bid`: `user_id` and `auction_id` must be UUIDs, `amount` must be greater than 0
- `status`: `0` = active, `1` = completed. In `GET /auction`, `status` is required; `0` applies no status filter
- Errors use the format `{"message": "...", "err": "bad_request", "code": 400, "causes": [{"field": "...", "message": "..."}]}`

Create an auction:

```bash
curl -X POST http://localhost:8080/auction \
  -H "Content-Type: application/json" \
  -d '{
    "product_name": "Laptop",
    "category": "Electronics",
    "description": "A brand new laptop",
    "condition": 0
  }'
```

List auctions in a category and get one by ID:

```bash
curl "http://localhost:8080/auction?status=0&category=Electronics"
curl http://localhost:8080/auction/<auction-id>
```

```json
{
  "id": "625f057d-6abb-4c7e-ad80-4787a84184e1",
  "product_name": "Laptop",
  "category": "Electronics",
  "description": "A brand new laptop",
  "condition": 0,
  "status": 0,
  "timestamp": "2024-06-05T12:00:00Z"
}
```

Place a bid and check the winner:

```bash
curl -X POST http://localhost:8080/bid \
  -H "Content-Type: application/json" \
  -d '{"user_id": "0b9f1c2e-4a51-4a8e-9a3c-1f2d3e4f5a6b", "auction_id": "<auction-id>", "amount": 1500}'

curl http://localhost:8080/auction/winner/<auction-id>
```

To verify automatic closing: create an auction, wait longer than `AUCTION_DURATION` (30 seconds with the example configuration), and fetch it again; its `status` changes from `0` (active) to `1` (completed). The `api.http` file contains ready-made requests for IDE HTTP clients.

Notes:

- There is no endpoint to create users; `GET /user/:userId` reads documents inserted directly into the `users` collection. `POST /bid` does not check that the user exists.
- `POST /bid` returns `201` as soon as the bid is queued. Bids for completed or expired auctions are dropped silently when the batch is processed.

## Project Structure

```text
.
├── cmd/auction/
│   ├── main.go              # Entry point: loads .env, connects to MongoDB, wires routes
│   └── .env.example         # Configuration template
├── configuration/
│   ├── database/mongodb/    # MongoDB connection
│   ├── logger/              # zap logger
│   └── rest_err/            # HTTP error format
├── internal/
│   ├── entity/              # Auction, Bid, User entities and repository interfaces
│   ├── usecase/             # Application logic and DTOs (bid batching lives here)
│   ├── infra/
│   │   ├── api/web/         # Gin controllers and request validation
│   │   └── database/        # MongoDB repositories (auto-close goroutine lives here)
│   └── internal_error/      # Domain error type
├── docs/ARCHITECTURE.md     # Layers and flows
├── api.http                 # Sample requests
├── Dockerfile
└── docker-compose.yml       # API + MongoDB
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
