# Softy Pinko — Docker

Holberton School learning project exploring containerization, service separation, Docker Compose and reverse proxying through seven incremental tasks. It is an educational example, not a hardened production deployment.

## Quick start

Prerequisites: Git and a working Docker installation (Docker Compose for the multi-container tasks).

```bash
git clone https://github.com/Antgst-Holberton/holbertonschool-softy-pinko-docker.git
cd holbertonschool-softy-pinko-docker/task0
docker build -t softy-pinko-hello .
docker run --rm softy-pinko-hello
```

Expected output: `Hello, World!`.

## Explore the multi-container example

From the repository root, enter [task6](task6). Its [Compose file](task6/docker-compose.yml) builds a Flask API, a frontend and an Nginx reverse proxy. The proxy routes `/api` to the backend and other requests to the frontend.

For an isolated development machine with port 80 free, run `docker compose up --build --scale back-end=2` from that directory. In another terminal, `curl http://localhost/api/hello` should return `Hello, World!`. Stop the stack with Ctrl+C, then run `docker compose down` from task6.

The Compose file publishes port 80 on the host without restricting it to loopback; do not run it on an exposed host or a shared network without reviewing its networking first.

## What the repository demonstrates

- [task0](task0): basic Docker image.
- [task1](task1): Flask API in a container.
- [task2](task2) and [task3](task3): separate frontend and backend.
- [task4](task4): Docker Compose.
- [task5](task5) and [task6](task6): reverse proxy and backend replicas.

The commands are based on the checked-in Dockerfiles, Compose configuration and API source. No image build or runtime test was executed during this documentation update.
