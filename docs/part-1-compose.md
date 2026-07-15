# Part 1: Understand Docker Compose

## Context

We have a web application written in **Go** that talks to a **MongoDB**
database.

Today, to work locally, developers start everything by hand:

1. the DB in the background: `docker run -d mongodb`
2. the app: `docker build .` then `docker run`

Problems with this approach:

- Both containers run on the **default Docker network**, so every other
  container on the machine can reach them (no isolation).
- The development loop is **slow**: the build is not automatic.
- It takes **more than three commands** to start the infrastructure.

## Why Docker Compose

Docker Compose manages **several containers at once**. It gives us:

- **A single command** to start the whole application (DB + app).
- A **much simpler** development loop.
- **Extra isolation**: by default, containers of the same Compose environment
  are placed in their own separate network.

## Goal

Starting from the provided web app and MongoDB database (both provided, the
Mongo image is public), write a **`compose.yml`** file that:

- manages **both containers** at the same time (app + DB);
- **rebuilds the Go app automatically** on every change to a `.go` file;
- **exposes the application** on port **`5000`** of your machine.
