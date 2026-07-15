# Part 2: Scaling & Load Balancing

## Context

We now have a small infrastructure: a **MongoDB** database and a **Go** web API
that talks to it.

We need to **scale the application** to handle more traffic, still using
Compose. Once scaled, we end up with several independent containers that are
**unreachable**, so we must add a third component: a **load balancer** (LB) to
spread traffic evenly across the replicas.

A load balancer also acts as a **reverse proxy**: the app is no longer exposed
directly on port `5000`. The load balancer sits in front of it and is the only
thing exposed.

## Resources

Follow the article **"Docker Compose Load Balancing and Scaling"** (provided in
the brief resources), using the **`dockercloud/haproxy`** image for the load
balancer.

## Steps

1. Try to scale the application through Compose (the file, or the command line).
2. Remove the app's port exposure so more than one container can run (e.g. 3).
3. Notice the application is no longer reachable from the web.
4. Add a third component, the load balancer, to `compose.yml`.
5. Configure it to route traffic to the Go application.
6. Try to reach the application again.
7. Repeat several times while watching the logs of the 3 replicas.
8. Confirm the traffic is correctly distributed across the replicas.

## Bonus

- Traffic to the load balancer is encrypted with **TLS**, and the application is
  reachable **only over `HTTPS://`**.
- The load balancer runs in **its own network**, while the app and the DB run in
  their own network too (**front-end / back-end** split).
