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

---

# PART 2

Brief: **[Part 2: Scaling & Load Balancing](docs/part-2-Azure.md)**

## The idea

In Part 1 we had **one** app container. To handle more traffic we want to run
**several replicas** of the app (for example 3) and place a **load balancer**
(LB) in front of them.

The load balancer does two jobs:

- **Spreads the traffic** evenly across the replicas.
- Acts as a **reverse proxy**: the app is no longer exposed directly. The LB is
  the only thing published, and it forwards requests to the replicas behind it.

We build this step by step.

> The brief points to the old article *"Docker Compose Load Balancing and
> Scaling"* with the `dockercloud/haproxy` image. That image discovers its
> backends through **legacy Docker links**, which **Docker Compose v2 no longer
> creates**, so it finds zero backends and resets every connection. We use the
> official **`haproxy`** image with DNS-based discovery instead, which is the
> modern equivalent that works with Compose v2.

## Step 1: Try to scale as-is → it fails

With the Part 1 `compose.yml`, try to run 3 replicas:

```sh
docker compose up --scale app=3
```

This **fails** with something like:

```
Bind for 0.0.0.0:5000 failed: port is already allocated
```

**Why:** the `app` service publishes `5000:8080`. Docker can bind host port
`5000` to **one** container only. Three replicas all want the same host port, so
it breaks. This is the exact problem the load balancer will solve.

## Step 2: Unpublish the app's host port

Drop the host side of the mapping: `"5000:8080"` becomes `"8080"`. Docker then
gives each replica a **random** host port and, more importantly, the app stays
reachable **inside the Compose network** on `8080`, which is all the load
balancer needs.

```yaml
  app:
    build: .
    env_file: .env
    ports:
      - "8080"
    develop:
      watch:
        - path: .
          action: rebuild
```

Now scaling works, all replicas start:

```sh
docker compose up --scale app=3
```

**Why it works now:** no replica fights for the same host port, so there is no
conflict.

## Step 3: Confirm the app is unreachable

```sh
curl http://localhost:5000/ping
# curl: (7) Failed to connect to localhost port 5000: Connection refused
```

**Why:** nothing is published on host port `5000` anymore. The replicas run, but
there is no door into them from the outside. That door will be the load
balancer.

## Step 4: Add the load balancer service

Add a third service, `lb`, to `compose.yml`, using the official `haproxy` image:

```yaml
  lb:
    image: haproxy:2.9
    volumes:
      - ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro
    ports:
      - "5000:80"
    depends_on:
      - app
```

What each line does:

- `image: haproxy:2.9` is the **official** image. It reads its config from
  `/usr/local/etc/haproxy/haproxy.cfg`.
- `volumes` mounts our own `haproxy.cfg` (next step) at that exact path.
- `ports: "5000:80"` publishes the **load balancer** on host port `5000`. From
  now on, `localhost:5000` hits the LB, not the app directly.
- `depends_on: [app]` starts the app replicas before the LB.

## Step 5: Write `haproxy.cfg` (DNS-based discovery)

Create `haproxy.cfg` next to `compose.yml`:

```
global
  log stdout format raw local0

defaults
  mode http
  log global
  option httplog
  timeout connect 5s
  timeout client 50s
  timeout server 50s

resolvers docker
  nameserver dns 127.0.0.11:53
  hold valid 10s

frontend http_in
  bind *:80
  default_backend app_back

backend app_back
  balance roundrobin
  server-template app 3 app:8080 check resolvers docker init-addr libc,none
```

The key parts:

- `resolvers docker` points haproxy at Docker's **internal DNS** (`127.0.0.11`),
  which knows where every container lives by name.
- `server-template app 3 app:8080` creates **3 backend slots**, each resolving
  the `app` service on port `8080` through that DNS. When you scale, the slots
  update automatically. No hard-coded IPs, no manual links.
- `balance roundrobin` sends each request to the next replica in turn.

> Gotcha: the config file **must end with a newline**. Without it haproxy fails
> to start with `Missing LF on last line` and the `lb` container crashes.

## Step 6: Start everything and reach the app through the LB

```sh
docker compose up -d --scale app=3
curl http://localhost:5000/ping
# {"message":"pong"}
```

**Why it works:** the request hits the load balancer on `5000`. haproxy asks the
Docker DNS for `app`, gets the 3 replica IPs, and forwards to one of them on
their internal `8080`.

## Step 7: Verify the traffic is distributed

Send a batch of requests:

```sh
for i in $(seq 1 12); do curl -s http://localhost:5000/ping > /dev/null; done
```

Then count how many each replica handled (use the **container** names, since
`docker compose logs` takes the service name, not `app-1`):

```sh
for c in 1 2 3; do
  echo "app-$c: $(docker logs simplon-compose-tp-app-$c 2>&1 | grep -c '"/ping"')"
done
```

The counts should be **roughly equal** (for example 7 / 7 / 7). That proves the
load balancing works.

## Bonus

### TLS / HTTPS only

Encrypt traffic **to the load balancer** so the app is reachable only over
`https://`. In practice: give haproxy a certificate (mounted as a volume) and
set the SSL env vars from the article, then publish `443` instead of / alongside
`80`.

### Separate front-end / back-end networks

Split the stack into two isolated networks so the LB cannot talk to the database
directly:

```yaml
networks:
  frontend:
  backend:

services:
  lb:
    networks: [frontend]
  app:
    networks: [frontend, backend]
  db:
    networks: [backend]
```

- **`frontend`**: `lb` + `app` (public-facing traffic).
- **`backend`**: `app` + `db` (private data traffic).

Only `app` sits on both, so it is the single bridge between the two. The LB has
no route to the DB, and the DB is never exposed to the front.
