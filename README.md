# Simplon Docker compose & Azure

A small Go (Gin) web API backed by MongoDB. Used to practice orchestrating a
multi-container app with Docker Compose, then scaling it behind a load
balancer.

The app exposes:

| Route          | What it does                                         |
| -------------- | ---------------------------------------------------- |
| `GET /`        | Inserts a document in MongoDB, returns its id + date |
| `GET /ping`    | Returns `{"message": "pong"}`                        |
| `GET /logs`    | Returns every document stored so far                 |
| `GET /healthz` | Health check, returns `{"status": "healthy"}`        |

## The two parts of this TP

This repo is split in two exercises. Each has its own brief and instructions:

- **[Part 1 : Understand Docker Compose](docs/part-1-compose.md)**
  Write a `compose.yml` that runs the Go app and MongoDB together, with an
  automatic rebuild on every `.go` change. App exposed on port `5000`.

- **[Part 2 : Scaling & Load Balancing](docs/part-2-Azure.md)**
  Scale the app to several replicas with Compose, then put an `haproxy` load
  balancer in front so traffic is spread across them. Bonus: TLS/HTTPS and
  separate front-end / back-end networks.

Do Part 1 first: Part 2 builds directly on the `compose.yml` you write there.

## Prerequisites

- Docker (with Compose v2)

## Environment variables

Copy the example file before running anything:

```sh
cp .env.example .env
```

| Variable       | Meaning          | Default |
| -------------- | ---------------- | ------- |
| `MONGODB_HOST` | MongoDB hostname | `db`    |
| `MONGODB_PORT` | MongoDB port     | `27017` |

## Quick start

```sh
docker compose up --build
curl http://localhost:5000/ping     # {"message":"pong"}
```

See each part's file for the full walkthrough.
