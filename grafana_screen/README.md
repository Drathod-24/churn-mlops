# Grafana and Prometheus screenshots (Day 4)

Taken on 2026-12-16 with the stack of Lab 4.1 (`docker compose up --build -d`), the API
serving model version 3. Traffic: 12 batches of normal customers (`--drift 0.0`), 4 invalid
requests (negative tenure, answered 422), then 20 batches after the price increase
(`--drift 1.0`), sent with `python -m churn.simulate`.

| File | What it shows |
|---|---|
| `01-grafana-dashboard.png` | The provisioned dashboard "Churn API - service and model": requests per second (200 and 422), p50/p95 latency, predicted churn rate rising from ~10 % to ~28 %, mean probability, mean `monthly_charges` rising from ~60 € to ~75 € (input drift), model version 3 |
| `02-grafana-dashboards-folder.png` | The dashboard provisioned from files in the folder "MLOps course" (no manual setup) |
| `03-prometheus-targets.png` | Prometheus scrapes `http://api:8000/metrics`: target UP |
| `04-prometheus-alerts.png` | The 3 alert rules of `monitoring/alerts.yml`, inactive during normal operation. `ChurnRateShift` stays inactive here because version 3 was retrained on the new market (Lab 4.3): its predicted churn rate stays below 35 %. With version 2 it fired at 0.406 in Lab 4.1 |
| `05-prometheus-alert-apidown-firing.png` | `ApiDown` firing after the API container was stopped (`docker compose stop api`) |
