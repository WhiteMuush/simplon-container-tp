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

---

# PART 1

Brief: **[Part 1: Understand Docker Compose](docs/part-1-compose.md)**

## My Compose configuration

The `compose.yml` defines two services:

```yaml
services:
  app:
    build: .
    env_file: .env
    ports:
      - "5000:8080"
    develop:
      watch:
        - path: .
          action: rebuild
  db:
    image: mongo
    command: ["mongod", "--port", "${MONGODB_PORT}"]
```

**`app`** service:

- `build: .` builds the image from the local `Dockerfile`.
- `env_file: .env` loads the environment variables (`MONGODB_HOST`,
  `MONGODB_PORT`).
- `ports: "5000:8080"` maps host port `5000` to the container's `8080`, so the
  API is reachable at `http://localhost:5000`.
- `develop.watch` with `action: rebuild` rebuilds the image automatically on any
  file change (this is what satisfies the "auto-build on `.go` change"
  requirement).

**`db`** service:

- `image: mongo` pulls the public MongoDB image (nothing to build).
- `command` starts `mongod` on the port given by `${MONGODB_PORT}` from `.env`.

Compose puts both services on their **own private network**, so `app` reaches
`db` by its service name (`db`), isolated from other containers on the machine.

## Testing the automatic rebuild (`docker compose watch`)

1. Start the stack in watch mode:

   ```sh
   docker compose watch
   ```

2. Check the current response:

   ```sh
   curl http://localhost:5000/ping
   # {"message":"pong"}
   ```

3. Open `main.go` and edit **line 57**, change the `pong` message:

   ```go
   c.JSON(200, gin.H{"message": "pong-updated"})
   ```

4. Save. Compose detects the change and **rebuilds the app automatically**.

5. Call the route again, the new message proves the rebuild worked:

   ```sh
   curl http://localhost:5000/ping
   # {"message":"pong-updated"}
   ```
