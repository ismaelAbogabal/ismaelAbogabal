# Plexy

**Nov 2026 to present · Creator**

Plexy is a Rust framework that builds **admin dashboards and REST APIs from annotated Rust types**. You describe your models, UI hints, actions, and guards with macros, and Plexy generates the rest:

- the database schema and migrations
- CRUD and action endpoints, with an OpenAPI 3.1 document
- a server-rendered, themeable admin dashboard

The host app mounts Plexy's routers into its own axum app and keeps control of authentication.

## Tech stack

[![Stack](https://skillicons.dev/icons?i=rust,postgres,htmx,rabbitmq,docker)](https://skillicons.dev)

- **Rust**, axum, sqlx, Postgres, Tokio
- **Procedural macros** for `derive(Model)`, actions, guards, pages, tasks, and tools
- **minijinja** templates with **htmx**, no JavaScript build step
- **Playwright** end-to-end tests

## How it works

```
#[derive(Model)] ─┐
                  ├─► Schema IR ─► Registry ─┬─► db       (queries, joins, transactions)
YAML models ──────┘                          ├─► migrate  (snapshot diff → SQL)
                                             ├─► api      (axum handlers, OpenAPI)
                                             └─► ui       (render engine, htmx)
```

Every feature reads from one **runtime schema IR**. Macros (or YAML files) produce the IR, and the database, API, UI, and migration engines all work from it. This is what lets models be defined without writing Rust code, and keeps every part of the system in step.

## Features

- **Diff-based migrations:** compares the current schema with a committed snapshot and writes versioned SQL
- **Guards and actions:** hooks that run before or after a write inside the transaction, or after commit
- **Permissions and roles:** a permission string for each operation, field-level permissions, and roles stored as data
- **Dashboards:** list, form, kanban, and calendar views, plus widget dashboards with live refresh
- **CSV import and export**, global search, and nested models
- **Background tasks:** cron and queue tasks, with a RabbitMQ adapter
- **MCP server:** exposes models and tools to AI agents
- **OpenTelemetry** logs and traces
- **Cargo features** for each part, so apps only compile what they use

## Built on Plexy

- **A ticket data SaaS:** a scraping and data platform with customer accounts, billing, subscriptions, a customer portal, and monitoring
- **A CRM** for managing leads and customers
- Shared scraping crates for an HTTP client, a headless browser, and caching
