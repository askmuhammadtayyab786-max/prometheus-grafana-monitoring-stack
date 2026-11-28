# prometheus-grafana-monitoring-stack

A production-grade **Prometheus + Grafana** monitoring stack: **node_exporter** and **cAdvisor** metrics, **Blackbox** external probing, **Alertmanager** notifications, and multi-window **burn-rate SLO alerting** — all running as a self-contained Docker Compose stack on a dedicated monitoring server, separate from the app it watches.

## What it does

- **Infrastructure metrics** — `node_exporter` for host-level metrics (CPU, memory, disk) and `cAdvisor` for per-container metrics are scraped directly from the application server.
- **Synthetic external probing** — Blackbox Exporter's `http_2xx` module probes the public-facing app endpoint the same way a real user would, so an outage is detected even if every internal exporter looks healthy.
- **Golden Signals via recording rules** — `sli:availability:5m`, `sli:error_ratio:5m` and `sli:latency_p95:5m` are pre-computed Prometheus recording rules, so dashboards and alerts query cheap, pre-aggregated series instead of re-running expensive expressions.
- **Multi-window, multi-burn-rate SLO alerting** — a fast-burn alert (`AvailabilityFastBurn`) fires within minutes on a severe error spike, while a slow-burn alert (`AvailabilitySlowBurn`) catches a sustained low-grade error rate that would otherwise exhaust the error budget unnoticed. This mirrors Google's SRE workbook approach rather than a single static threshold.
- **Error-budget tracking** — `slo:budget_remaining:1h` turns the SLO target (here, 99.2%) into a live, queryable "how much budget is left" number.
- **Resource and exporter health alerts** — `HighCPU`, `DiskAlmostFull` and `MonitoringTargetDown` catch host-level problems and silent exporter failures before they become outages.
- **Alertmanager routing** — alerts route to email (SMTP) by default; `alertmanager.yml.example` is a redacted template so real credentials never ship in the repo.
- **Grafana** — ships in the same Compose stack, pre-wired to read from this Prometheus, for dashboards on top of the metrics above.

## Architecture

```
            Application server                       Monitoring server
        ┌─────────────────────────┐             ┌──────────────────────────┐
        │  node_exporter (:9100)  │────scrape───▶│                          │
        │  cAdvisor      (:8080)  │────scrape───▶│       Prometheus         │
        └─────────────────────────┘             │   (recording + alert     │
                                                  │        rules)           │
        Public endpoint (HTTPS)                  │           │             │
        ┌─────────────────────────┐             │           ▼             │
        │        FileForge app    │◀──probe─────│   Blackbox Exporter      │
        └─────────────────────────┘             │                          │
                                                  │           │             │
                                                  │           ▼             │
                                                  │      Alertmanager       │
                                                  │      (email routing)    │
                                                  │                          │
                                                  │         Grafana          │
                                                  │      (dashboards)        │
                                                  └──────────────────────────┘
```

Prometheus and the app it watches live on **separate hosts** — if the app server goes down entirely, monitoring and alerting keep working.

## Burn-rate alerting, explained

A single "error rate > X%" threshold either fires too late on a severe outage or stays silent on a slow leak. This stack uses two windows against the same 99.2% SLO target:

| Alert | Window | Threshold | Catches |
|---|---|---|---|
| `AvailabilityFastBurn` | 5m | 14.4× burn rate | A severe spike that would exhaust the whole monthly error budget in ~2 days |
| `AvailabilitySlowBurn` | 30m | 6× burn rate | A sustained low-grade problem that would exhaust the budget in ~5 days |

## Tech stack

Prometheus · Grafana · Blackbox Exporter · Alertmanager · node_exporter · cAdvisor · Docker Compose

## Related project

Extracted from a larger SRE practice repo, [sre-fileforge](https://github.com/askmuhammadtayyab786-max/sre-fileforge), which also covers Loki log aggregation and Grafana Alloy.
