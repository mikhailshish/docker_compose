# Flask, PostgreSQL and Redis with Docker Compose

**Mikhail Shishmakov · MIPT · DevOps coursework · Assignment 3, variant 2**

This four-service application demonstrates how caching changes the behavior of a database-backed counter. Request `/visits` twice within ten seconds and compare the responses. With Redis available, the second request returns the cached value without incrementing the counter.

## Architecture

| Service | Responsibility |
| --- | --- |
| [Nginx](nginx/) | Receives HTTP requests on port 80 and forwards them to the application. |
| [Flask and Gunicorn](app/) | Serve the web page, counter and health endpoint. |
| PostgreSQL 15 | Stores the counter in a named volume. The application increments it on a cache miss. |
| Redis 7 | Caches the latest counter value for ten seconds. |

[Compose configuration](compose.yaml) · [Application code](app/app.py) · [Screenshots](screenshots/)

## Run locally

Use Docker with the Compose plugin and make sure port 80 is available. From a fresh clone, copy the example configuration and set local database credentials in `.env`. Keep that file out of Git.

~~~bash
git clone https://github.com/mikhailshish/docker_compose.git
cd docker_compose
cp .env.example .env
~~~

After editing `.env`, start the services and check their status.

~~~bash
docker compose up --build -d
docker compose ps
curl -i http://localhost/health
~~~

Open [the home page](http://localhost/) in a browser. The health endpoint returns HTTP 200 when PostgreSQL and Redis are both reachable and HTTP 503 when either check fails.

## Observe a cache miss and a cache hit

Run these requests against a fresh stack with no other traffic.

~~~bash
curl -s http://localhost/visits
curl -s http://localhost/visits
sleep 11
curl -s http://localhost/visits
~~~

| Request | Expected `cached` | Expected `total` |
| --- | --- | --- |
| First request with an empty cache | `false` | Previous total plus one |
| Immediate repeat | `true` | Unchanged |
| After the cache entry expires | `false` | Increases by one again |

The counter measures cache misses. It cannot be used to count every HTTP request or identify unique visitors.

## Stop the application

~~~bash
docker compose down
~~~

The named PostgreSQL volume retains the counter between runs.
