# tetrazero-observability

Shared **Elasticsearch + Kibana + EDOT OpenTelemetry Collector** stack for self-hosted tetrazero services (AnimeManager, Caddy apps, etc.).

One Compose project exposes a Docker network named **`tetrazero-observability`**. Other projects join that network and send OTLP to `http://otel-collector:4318`.

## Prerequisites

- Docker Engine + Compose v2
- **≥ 4 GB RAM** for Docker (Elasticsearch uses a 2 GB heap by default)
- Host ports: `9200`, `5601`, `4317`, `4318` (loopback-bound by default)

## Quick start

```bash
cp .env.example .env
docker compose up -d
docker compose ps
```

| Service | URL | Credentials |
|---------|-----|-------------|
| Kibana | http://127.0.0.1:5601 | `elastic` / `elastic` |
| Elasticsearch | http://127.0.0.1:9200 | `elastic` / `elastic` |
| OTLP HTTP | http://127.0.0.1:4318 | — |
| OTLP gRPC | http://127.0.0.1:4317 | — |

## Wire another Compose project

1. Start this stack first.
2. In the app `docker-compose.yml`:

```yaml
networks:
  app:
    driver: bridge
  observability:
    external: true
    name: tetrazero-observability

services:
  my-api:
    networks: [app, observability]
    environment:
      OTEL_EXPORTER_OTLP_ENDPOINT: http://otel-collector:4318
```

3. Add browser CORS origins to [`otel-collector-config.yaml`](otel-collector-config.yaml) if the app sends OTLP from the browser.

## Public access (tetrazero + Caddy)

Register in TetrazeroDashboard `services.yaml`:

```yaml
  observability:
    label: Observability (Elastic)
    path: /home/william/tetrazero-observability
    compose_files: [docker-compose.yml]
    autostart: true
    port: 5601
    hostname: observability.tetrazero.com
    group: infrastructure
```

Set `KIBANA_PUBLIC_URL=https://observability.tetrazero.com` in `.env`.

## Per-app dashboards

Dashboard bundles live in each application repo (e.g. AnimeManager `observability/dashboards/`). Import with that project's installer script against this Kibana instance.

## Stop / reset

```bash
docker compose down      # keep data
docker compose down -v   # wipe volumes
```

## Architecture

```
App containers (on network tetrazero-observability)
    │ OTLP HTTP :4318
    ▼
otel-collector
    ▼
Elasticsearch :9200
    ▼
Kibana :5601
```

Development only — fixed credentials and trial license. Do not expose Elasticsearch or OTLP ports publicly without auth.
