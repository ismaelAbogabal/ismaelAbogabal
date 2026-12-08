# Hi, I'm Ismael 👋

**Backend and mobile developer.** I build distributed systems in **Go** and **Rust** and cross-platform apps in **Flutter**, from the first commit to production, CI/CD, and monitoring.

- ⚙️ Currently building a distributed scraping and data platform in Go on Kubernetes
- 📱 Shipped Flutter apps to Google Play and the App Store, including Android TV
- 🧩 I enjoy hard problems: scheduling, offline-first apps, scaling, and debugging production
- 🤝 Available for freelance work and open to working with people who have great ideas

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ismael-abogabal-3608a618b/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gabalismael@gmail.com)
[![Upwork](https://img.shields.io/badge/Upwork-6FDA44?style=for-the-badge&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~013185f1270a345396)

## 🚀 Featured projects

### [Plexy](./projects/plexy.md)
*Nov 2026 to present · Creator*

A Rust framework that builds admin dashboards and REST APIs from annotated Rust types. You describe the models with macros, and Plexy generates the database schema, migrations, API, OpenAPI document, and an htmx dashboard.

- One **schema IR** drives the database, migrations, API, and UI, so models can also be defined in YAML
- Diff-based migrations, guards and actions, roles and permissions, background tasks, and an **MCP server** for AI agents
- Powers a ticket data SaaS (with billing and a customer portal) and a CRM

`Rust` `axum` `sqlx` `PostgreSQL` `htmx` `Proc macros`

### [Ticket Inventory Scraping Platform](./projects/scraper.md)
*Jul 2024 to present · Main developer*

A distributed system that collects ticket inventory for live events, processes it for each team, and exports it to broker platforms automatically. I built it in Node.js, then redesigned and rewrote it in Go.

- Scheduler, queue, and autoscaled workers on **Kubernetes** (Helm, KEDA)
- Pluggable scrapers, proxy and session health management, and a multi-tenant dashboard with RBAC
- Full observability with **OpenTelemetry, Prometheus, Grafana, and Loki**

`Go` `PostgreSQL` `RabbitMQ` `Kubernetes` `HTMX` `GitHub Actions`

### [MAWAQIT, Android TV](./projects/mawaqit.md)
*Jan 2022 to Nov 2023 · Android TV developer* · [Google Play](https://play.google.com/store/apps/details?id=com.mawaqit.androidtv)

The app that runs on screens in mosques and shows prayer times, the Adhan, and announcements.

- Built a **declarative scheduling system**: developers describe screens or sequences of screens with start times and durations, and the app runs them
- **Offline mode** with long-term caching, plus **automatic updates** for TVs nobody touches
- **CI/CD** that rolls releases out to Google Play, and **Crowdin** automation for 20+ languages

`Flutter` `Dart` `Android TV` `Crowdin` `CI/CD`

### [Rsrvit](./projects/rsrvit.md)
*Mobile developer* · [Google Play](https://play.google.com/store/apps/details?id=com.rsrvit.app)

A reservation app where customers book time slots and businesses manage their listings and availability.

- Built the **Android and iOS** apps: map search, calendar booking, payments, chat, and push notifications
- **CI/CD** with Fastlane and Firebase App Distribution

`Flutter` `Firebase` `Google Maps` `Fastlane`

## 🛠️ Tech stack

**Languages**

[![Languages](https://skillicons.dev/icons?i=go,rust,ts,js,dart)](https://skillicons.dev)

**Backend**

[![Backend](https://skillicons.dev/icons?i=nodejs,express,nestjs,nextjs,graphql)](https://skillicons.dev)

**Mobile**

[![Mobile](https://skillicons.dev/icons?i=flutter,androidstudio)](https://skillicons.dev)

**Databases and messaging**

[![Databases](https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,elasticsearch,firebase,rabbitmq)](https://skillicons.dev)

**DevOps and observability**

[![DevOps](https://skillicons.dev/icons?i=docker,kubernetes,githubactions,nginx,prometheus,grafana,linux,git)](https://skillicons.dev)
