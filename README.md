# Simplon Docker compose & Azure

A small Go (Gin) web API backed by MongoDB, orchestrated with Docker Compose and
scaled behind an haproxy load balancer.

Routes:

| Route          | What it does                                         |
| -------------- | ---------------------------------------------------- |
| `GET /`        | Inserts a document in MongoDB, returns its id + date |
| `GET /ping`    | Returns `{"message": "pong"}`                        |
| `GET /logs`    | Returns every document stored so far                 |
| `GET /healthz` | Health check, returns `{"status": "healthy"}`        |

## The two parts of this TP

The full briefs and explanations live in `docs/`:

- **[Part 1: Understand Docker Compose](docs/part-1-compose.md)**
- **[Part 2: Scaling & Load Balancing](docs/part-2-Azure.md)**

This README only lists what to run to make each part work.

## Prerequisites

- Docker (with Compose v2)

## Setup

```sh
cp .env.example .env
```

| Variable       | Meaning          | Default |
| -------------- | ---------------- | ------- |
| `MONGODB_HOST` | MongoDB hostname | `db`    |
| `MONGODB_PORT` | MongoDB port     | `27017` |

---

# PART 1 — Run

Start the stack (app + MongoDB):

```sh
docker compose up --build
```

Test:

```sh
curl http://localhost:5000/ping     # {"message":"pong"}
```

### Live rebuild on file change

```sh
docker compose watch
```

Edit `main.go` line 57 (the `pong` message), save, then `curl` again to see the
new response. Compose rebuilds the app automatically.

---

# PART 2 — Run scaled behind the load balancer

Requires `haproxy.cfg` (at the repo root) and the `lb` service in `compose.yml`.

Start with 3 app replicas + haproxy:

```sh
docker compose up -d --scale app=3
```

Test through the load balancer:

```sh
curl http://localhost:5000/ping     # {"message":"pong"}
```

Check the traffic is spread across the 3 replicas:

```sh
for i in $(seq 1 12); do curl -s http://localhost:5000/ping > /dev/null; done
for c in 1 2 3; do
  echo "app-$c: $(docker logs simplon-compose-tp-app-$c 2>&1 | grep -c '"/ping"')"
done
```

Counts should be roughly equal (e.g. 7 / 7 / 7).

### Troubleshooting

- **`Connection reset by peer`**: the `lb` container is down. Check
  `docker compose logs lb`.
- **`Missing LF on last line`**: `haproxy.cfg` must end with a newline, or
  haproxy refuses to start.

## Stop

```sh
docker compose down
```
