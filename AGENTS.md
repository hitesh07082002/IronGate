# IronGate

API gateway in Go, built on the standard `net/http` library: routing, JWT auth, Redis rate limiting, retries, load balancing, circuit breaking, Prometheus/Grafana and OpenTelemetry.

Read [README.md](./README.md) first. [docs/architecture.md](./docs/architecture.md) describes how the code works today; if it disagrees with the code, fix the doc. Design decisions are in [docs/adr/](./docs/adr/).

## Request pipeline

**Outer chain** (`http.Handler` middleware): Tracing → Router → Metrics → Auth → RateLimiter → Proxy

**Inner chain** (`http.RoundTripper` transport): Retry → Load Balancer → Circuit Breaker → Base Transport

Router stores the matched `RouteConfig` in `context.Context`. All downstream middleware reads config from context, not globals.

## Engineering Rules

1. Standardized error response: `{"error": string, "code": int, "request_id": string}`
2. Header sanitization: strip `X-User-ID`, `X-User-Role`, `X-Request-ID` from all incoming requests before processing
3. Metrics labels: only `{service}` — never path, user ID, or any unbounded value
4. Never buffer response bodies in middleware
5. Rate limiter client IP: trust `X-Forwarded-For` only from known proxy IPs
6. JWT parsing: explicitly enforce `alg=HS256`, reject `none` and mismatched algorithms
7. Circuit breaker: per-target (`host:port`), only 5xx + upstream transport failures count; caller-side deadlines do not
8. Retry: idempotent methods only (GET, HEAD, PUT, DELETE, OPTIONS). Clone request on each attempt.
9. All state machines must pass `go test -race` with 100 concurrent goroutines
10. Rate limiter fails-open when Redis is unreachable

## Commands

```bash
IRONGATE_TEST_REDIS_ADDR=127.0.0.1:6379 make test       # run all tests, including Redis integration coverage
IRONGATE_TEST_REDIS_ADDR=127.0.0.1:6379 make coverage   # enforce the 70% statement coverage gate
IRONGATE_TEST_REDIS_ADDR=127.0.0.1:6379 make test-race  # run race-enabled tests
make benchmark-test                                     # exercise the Python benchmark runner contract
make benchmark                                          # run the full benchmark suite
make lint       # gofmt check + go vet
make all        # alias to build
make build      # compile gateway binary
make clean      # remove generated binaries and coverage artifacts
make run        # start gateway on :8080
./demo.sh       # local under-five-minute demo flow
```

`make test`, `make coverage`, and `make test-race` require a running Redis instance when you want the Redis-backed integration tests to execute locally. Without `IRONGATE_TEST_REDIS_ADDR`, those Redis integration tests are skipped.
Run `mise install` once in the repo root to install the pinned `k6` toolchain used by `make benchmark`, `make load-test`, and `./demo.sh`.

## Config

Gateway runtime config lives in `configs/gateway.yaml`. Current route-level settings include `auth_required`, `timeout`, `rate_limit`, `retry`, `load_balancer`, and `targets`. Top-level `circuit_breaker` and `redis` config are also live.
