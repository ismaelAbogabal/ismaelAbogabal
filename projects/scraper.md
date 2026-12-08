# Ticket Inventory Scraping Platform

**Jul 2024 to present**

A distributed system that collects ticket inventory for live events from several platforms, cleans and filters it for each team, and exports it automatically to ticket broker platforms. A multi-tenant web dashboard lets teams manage events, filtering rules, and exports.

**My role:** main developer. I built the first version in Node.js, then redesigned and rewrote the whole system in Go for performance and scale.

## Tech stack

[![Stack](https://skillicons.dev/icons?i=go,nodejs,postgres,rabbitmq,docker,kubernetes,prometheus,grafana,githubactions)](https://skillicons.dev)

- **Backend:** Go, chi, GORM, Uber Fx (dependency injection), cobra (CLI)
- **Data:** PostgreSQL (read replicas), RabbitMQ / PostgreSQL-backed queue, S3-compatible object storage
- **Dashboard:** server-rendered Go templates with HTMX, Alpine.js, and Chart.js
- **Infrastructure:** Kubernetes with Helm, KEDA autoscaling, GitHub Actions CI/CD
- **Observability:** OpenTelemetry, Prometheus, Grafana, Loki, Vector

## Architecture

```
Scheduler (cron) → Queue → Workers
                             ├── scrape events (in parallel)
                             ├── merge results into inventory
                             └── export to each team's broker platforms
```

- **Scheduler, queue, and workers:** a cron scheduler publishes tasks, and autoscaled workers process them in parallel, with priorities, retries, and correlation IDs that link the tasks of each scraping cycle.
- **Pluggable scrapers:** a scraper registry with one shared interface, so adding a new ticket platform does not touch the rest of the pipeline.
- **Data pipeline:** results are written to staging tables, merged into the main inventory, then turned into a filtered view for each team and exported to broker platforms or S3.
- **Proxy and session management:** a pool of proxies and sessions with automatic health checks that take failing ones out of rotation.
- **Multi-tenant dashboard:** team isolation, role-based access control (RBAC), CSRF protection, and per-team filtering rules.
- **Observability:** traces, metrics, and logs across all services, with Grafana dashboards and alert rules.
- **Debugging tools:** raw responses from the platforms are archived per event, so production issues can be replayed and investigated.
