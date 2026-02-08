# ecommerce-iyzico-callback (Java 17 + Spring Boot 3.x)

Prod-ready demo for **IyziCo payment callback/webhook** processing:
- `POST /api/payments/iyzico/callback` with body `{ "token": "..." }`
- Security: IP allowlist, shared secret (constant-time compare), IP-based rate limit
- Verification: calls `IyzicoClient.retrieve(token)` (stub by default, easily mockable)
- Persistence: Postgres (prod) + Flyway migrations; tests run on H2 (PostgreSQL mode) so `mvn test` does **not** require Docker
- Replay/idempotency: already-processed PAID payments return 200 with outcome `IDEMPOTENT` and do not re-commit stock
- Observability: audit logs, Micrometer metrics, correlation id (`X-Correlation-Id`)

## Run tests (Docker-free)
```bash
mvn test
```

## Run with Docker Compose (app + Postgres)
```bash
docker compose up --build
```

Open: http://localhost:8080/

Try:
```bash
curl -i -X POST http://localhost:8080/api/payments/iyzico/callback \
  -H 'Content-Type: application/json' \
  -H 'X-Callback-Secret: change-me' \
  -H 'X-Forwarded-For: 127.0.0.1' \
  -d '{ "token": "demo-ok" }'
```

> Stub Iyzico client treats tokens ending with `-ok` as `SUCCESS`.

## Kubernetes
```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
# optional:
kubectl apply -f k8s/hpa.yaml
```

Update `image:` in `k8s/deployment.yaml` to your registry image.

## Configuration
- `app.security.ip-allowlist`: allowed IPs (string match in this demo)
- `app.security.callback-secret`: shared secret via header `X-Callback-Secret`
- `app.security.rate-limit.requests-per-minute`: per-IP RPM

Notes:
- IP resolution uses `X-Forwarded-For` first hop, then `remoteAddr`.
- Rate limiting is in-memory for demo.
- Checkout flow is simplified: order/payment are created on callback based on verified Iyzico result.


## Profiles
- Default: H2 file DB (Docker-free) so `mvn spring-boot:run` works out of the box.
- Prod: Postgres (use `--spring.profiles.active=prod` or provide datasource env vars).


### Iyzico client
By default the app wires a `StubIyzicoClient` via `IyzicoClientConfig` when no other `IyzicoClient` bean is provided.
# e-comerce
