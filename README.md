# Prometheus + Grafana Monitoring Stack

A local observability stack that runs with one command: two sample apps (Flask and FastAPI) exposing Prometheus metrics, a load generator to keep traffic flowing, Prometheus to scrape it all, and Grafana to visualize it.

## Services

| Service | What it does | Port |
| --- | --- | --- |
| `fastapi-app` | Sample FastAPI app with a `/metrics` endpoint (prebuilt image) | 8000 |
| `flask-app` | Sample Flask app with `prometheus_flask_exporter`; endpoints `/one`–`/four` with random latency, plus `/error` (HTTP 500) | 5001 |
| `flask-load-generator` | 4 threads hitting random Flask endpoints so there's always traffic to watch | — |
| `prometheus` | Scrapes all three jobs every 15s | 9090 |
| `grafana` | Dashboards for the metrics | 3000 |

## Quick start

```bash
docker compose up --build
```

Then open:

- Grafana: http://localhost:3000 (default login `admin` / `admin` — change the password in `docker-compose.yaml`)
- Prometheus: http://localhost:9090
- Flask app: http://localhost:5001/one
- FastAPI app: http://localhost:8000/

## Dashboards

Import into Grafana (Dashboards → Import):

- `flask-dashboard.json` — Flask request rate, errors, and latency (including p50)
- `grafana-dashboard.json` — FastAPI dashboard: request rate, response time, CPU and memory usage

## Try the APIs

Postman collections are included: `flask-collection.json` and `fastapi-collection.json`. Import them into Postman to hit the sample endpoints.

## How it works

Prometheus scrapes `flask-app:5000/metrics`, `fastapi-app:8000/metrics`, and itself every 15 seconds (see `prometheus.yml`). The load generator keeps the Flask endpoints busy so the dashboards show live request rates, latencies, and errors.
