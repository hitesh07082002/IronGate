# IronGate

An API gateway written in Go using only the standard `net/http` library. It sits in front of your services and handles routing, JWT auth, rate limiting, retries, load balancing and circuit breaking, with Prometheus, Grafana and OpenTelemetry tracing built in.

It also ships a chaos "observatory" that breaks things on purpose (kills replicas, slows Redis, floods routes) so you can watch the gateway recover in Grafana.

## Highlights

- **Routing:** longest-prefix match from a YAML config, with per-route allowed methods and timeouts.
- **Auth:** JWT with `HS256` enforced (`alg=none` and other algorithms are rejected). Identity headers from clients are stripped and replaced with trusted ones.
- **Rate limiting:** sliding window in Redis, per user or IP. If Redis is down, requests are let through rather than blocked.
- **Retries:** exponential backoff with jitter, only for methods that are safe to repeat.
- **Load balancing:** round robin, weighted round robin and least connections.
- **Circuit breaking:** per upstream host, with failover to healthy replicas and a half-open state for recovery.
- **Observability:** Prometheus metrics (labelled by service only, so the number of series stays small), Grafana dashboards, OpenTelemetry traces with exemplars.
- **Operations:** hot reload of the config with rollback if the new one is invalid, and graceful shutdown that marks the gateway not-ready before draining requests.

## How a request flows

```mermaid
flowchart LR
    C["Client"] --> O["Tracing → Router → Metrics → Auth → Rate limiter → Proxy"]
    O --> T["Retry → Load balancer → Circuit breaker → HTTP"]
    O -. counts .-> R["Redis"]
    T --> U["user-service ×2"]
    T --> S["order-service ×2"]
    T --> P["payment-service ×1"]
    O -. metrics .-> PR["Prometheus"] --> G["Grafana"]
```

Request-level work (auth, rate limits) runs as `http.Handler` middleware. Connection-level work (retries, picking a replica, circuit breaking) runs inside the proxy's `http.RoundTripper`. [docs/architecture.md](./docs/architecture.md) explains each layer, and [docs/adr/](./docs/adr/) records why it was built this way.

## Performance

Measured on an Apple M4 (10 cores, 16 GB) with k6, everything running in Docker on one machine:

| Scenario | Result |
|---|---|
| Public routing, 24 users | **3,800 req/s**, p50 4.8 ms, p95 12.9 ms, p99 32 ms |
| Full pipeline (auth, rate limit, retry, load balancing), 24 users | p50 2.9 ms, p95 6.5 ms, p99 11 ms |
| Rate limiting, one user | first 20 requests allowed, then 111,042 requests rejected with `429` |

Full results and the circuit-breaker chart are in [docs/benchmarks.md](./docs/benchmarks.md).

## Try it

You need Docker, `make`, `curl` and [mise](https://mise.jdx.dev). Go and Redis are not needed locally.

```bash
git clone https://github.com/hitesh07082002/IronGate.git
cd IronGate
mise install   # installs the pinned k6 version
./demo.sh
```

The demo starts the stack, logs in, calls protected routes, reads `/metrics`, runs a smoke test and shuts everything down. It ends with `Demo completed successfully.` The first run takes a minute or two while Docker builds.

To keep the stack running afterwards, use `./demo.sh --keep-stack`:

- Gateway: http://127.0.0.1:8080
- Prometheus: http://127.0.0.1:9090
- Grafana: http://127.0.0.1:3000 (`admin` / `admin`)

Stop it with `./demo.sh --teardown`. For a step-by-step version with `curl`, see [docs/demo-walkthrough.md](./docs/demo-walkthrough.md).

## Chaos observatory

The observatory adds Tempo, the OpenTelemetry Collector, Toxiproxy and a control API on port 9000. It has 9 scenarios: `happy-path`, `auth-wall`, `rate-limit-storm`, `single-replica-death`, `upstream-5xx-retry`, `circuit-breaker-recovery`, `cascading-failure`, `redis-impaired` and `latency-injection`.

```bash
export JWT_SECRET=test-secret GRAFANA_ADMIN_USER=admin GRAFANA_ADMIN_PASSWORD=admin \
       ADMIN_TOKEN=admin-token DEMO_TOKEN=demo-token
make observatory-up

# run a scenario
curl -X POST http://127.0.0.1:9000/api/scenarios/circuit-breaker-recovery/run \
  -H "Authorization: Bearer demo-token" -H "Content-Type: application/json" \
  -d '{"intensity":"severe","duration":60}'

make observatory-reset   # clear state between runs
make observatory-down
```

Live events stream from http://127.0.0.1:9000/api/events.

## Tests

```bash
make lint
make build
IRONGATE_TEST_REDIS_ADDR=127.0.0.1:6379 make test        # Redis tests are skipped without this
IRONGATE_TEST_REDIS_ADDR=127.0.0.1:6379 make test-race
IRONGATE_TEST_REDIS_ADDR=127.0.0.1:6379 make coverage    # fails under 70%
make benchmark                                           # full k6 suite, results in benchmarks/results/
```

## Deploying

IronGate runs on one Linux server with Caddy in front for HTTPS. Only ports 80 and 443 are open, and `/metrics` is blocked from the internet. See [deploy/README.md](./deploy/README.md).

## Docs

- [How it works](./docs/architecture.md)
- [Design decisions](./docs/adr/)
- [Benchmarks](./docs/benchmarks.md)
- [Demo walkthrough](./docs/demo-walkthrough.md)
- [Troubleshooting](./docs/troubleshooting.md)
- [Deploying](./deploy/README.md)
