# Architect Mission Report

**Agent**: architect  
**Generated**: 2026-08-10T01:03:14.520Z

---

## Architecture Style

Service-oriented architecture (SOA) with independently deployable services packaged as Docker containers and orchestrated via Docker Compose.

## Components

- **React Dashboard** (Frontend SPA): Operator web UI for fleet monitoring; displays map, device list, detail view and uses WebSocket for real‑time updates.
- **API Gateway** (API Layer): Single entry point for all REST calls; routes to backend services, enforces API‑key authentication and aggregates responses.
- **API Key Auth Service** (Authentication): Validates API keys per customer, injects tenant context into requests, and records audit trails for privileged actions.
- **Device Management Service** (Backend Service): CRUD operations for device records, metadata updates, deactivation, and audit logging of changes.
- **Telemetry Ingestion Service** (Backend Service): Receives telemetry via HTTPS, validates schema, writes time‑series data to TimescaleDB, updates Redis cache, and publishes events for real‑time consumers.
- **Alerting Service** (Backend Service): Evaluates configurable alert rules against incoming telemetry, creates alert records, and triggers email notifications.
- **WebSocket Notification Service** (Real‑time Service): Subscribes to Redis Pub/Sub channels for device state changes and pushes updates to connected UI clients via WebSocket.
- **Email Notification Service** (Integration Service): Formats alert emails and sends them via SMTP; falls back to logging in development.
- **TimescaleDB (PostgreSQL)** (Database): Relational store for device metadata, audit logs, and time‑series telemetry using TimescaleDB extensions for efficient queries.
- **Redis** (Cache & Pub/Sub): In‑memory cache for latest device state and Pub/Sub broker for real‑time event distribution.

## Tech Stack

- **Frontend**: React + TypeScript (Vite) — React offers a large ecosystem, component‑driven architecture and excellent TypeScript support. Vite provides fast dev server start‑up and HMR, keeping developer productivity high. Angular adds unnecessary ceremony for a simple dashboard, while Vue, though lightweight, has a smaller pool of senior engineers in our team.
- **API / Backend Services**: NestJS (Node.js) with TypeScript — NestJS gives a modular, decorator‑based architecture similar to Spring, but leverages our existing JavaScript/TypeScript expertise, enabling rapid delivery. Spring Boot is powerful but adds Java runtime overhead and a steeper learning curve for the current team. Django is mature but its monolithic request‑response model makes separating services less straightforward.
- **Database**: TimescaleDB (PostgreSQL 15) — TimescaleDB extends PostgreSQL with native time‑series capabilities, allowing efficient storage and queries of high‑frequency telemetry while preserving relational features for device metadata and audit logs. Plain PostgreSQL would require manual partitioning for performance; InfluxDB is a good time‑series DB but lacks strong relational integrity and would require a second database technology to store device metadata.
- **Cache & Pub/Sub**: Redis 7 — Redis provides both low‑latency key‑value caching for the latest device state and built‑in Pub/Sub needed for real‑time WebSocket updates. Memcached lacks Pub/Sub, and RabbitMQ adds unnecessary broker complexity for simple fan‑out events.
- **Authentication**: API‑Key Guard (NestJS custom strategy) — For the MVP, a simple API‑key per customer meets security needs without the operational overhead of an OAuth server. OAuth2 is overkill for machine‑to‑machine access, and JWT with login flows adds unnecessary UI and token management.
- **Email Integration**: NodeMailer (SMTP) — NodeMailer works with any SMTP server (including local dev mock) and keeps the stack pure JavaScript. SendGrid and SES are hosted services that add external dependencies and cost, which are unnecessary for the initial version.
- **Containerization**: Docker — Docker is universally supported, integrates with CI pipelines, and ensures environment parity across developers and production. Podman offers similar capabilities but has less tooling integration in CI. Direct host installs hinder reproducibility.
- **Orchestration**: Docker Compose (development & single‑node production) — The target scale (few thousand devices) can be served by a single node; Docker Compose provides simple multi‑container orchestration without the operational burden of Kubernetes. Kubernetes is unnecessary complexity at this stage; Docker Swarm is deprecated in many environments.
- **CI/CD**: GitHub Actions — GitHub Actions integrates natively with the repository, offers free minutes for open source, and supports Docker build/push pipelines. GitLab CI would require moving the repo, and Jenkins adds server maintenance overhead.
- **Testing**: Jest (unit) + Cypress (end‑to‑end) — Jest provides fast, isolated unit testing with built‑in mocking for TypeScript. Cypress gives reliable browser‑based E2E tests with an intuitive UI. Mocha lacks built‑in TypeScript support; Playwright is comparable to Cypress but Cypress’s time‑travel debugging is preferred for UI teams.
- **Observability**: Prometheus (metrics) + Grafana (dashboards) + Loki (logs) — Prometheus + Grafana are open‑source, lightweight, and integrate easily with Docker Compose. Loki provides centralized log aggregation without the heavy resource footprint of ELK. Datadog is a SaaS solution that adds cost; ELK is more complex to operate for the expected load.

## Epics

- **EPIC-1** Device Management: Enable operators to register, update, deactivate, and audit devices and their metadata through the UI and API.
- **EPIC-2** Telemetry Ingestion: Collect telemetry from devices, validate schema, store time‑series data, cache latest state, and publish real‑time events.
- **EPIC-3** Real‑Time Fleet Dashboard: Provide a map and grid view that auto‑refreshes via WebSocket, allowing operators to monitor device status with low latency.
- **EPIC-4** Device Detail & History: Show per‑device telemetry graphs for the last 24 hours, recent alerts, static info, and allow operators to add notes.
- **EPIC-5** Alerting & Rules Engine: Let operators define simple threshold‑based rules, evaluate them against incoming telemetry, record alerts, and send optional email notifications.
- **EPIC-6** External REST API: Expose a versioned, API‑key protected REST API for external systems to list devices, fetch latest status, retrieve telemetry history, and query alerts.
- **EPIC-7** Observability & Monitoring: Instrument all services with metrics and structured logs, expose health endpoints, and provide Grafana dashboards for operational visibility.

## Architecture Diagram

```mermaid
graph TD
    subgraph Frontend
        UI[React Dashboard]
    end
    subgraph Backend
        API[API Gateway / NestJS]
        DeviceSvc[Device Management Service]
        TelemetrySvc[Telemetry Ingestion Service]
        AlertSvc[Alerting Service]
        WS[WebSocket Notification Service]
        EmailSvc[Email Notification Service]
        Auth[API Key Auth Service]
    end
    subgraph DataStore
        PG["TimescaleDB (PostgreSQL)"]
        Redis[Redis Cache & Pub/Sub]
    end
    UI -->|WebSocket| WS
    UI -->|REST| API
    API --> Auth
    API --> DeviceSvc
    API --> TelemetrySvc
    API --> AlertSvc
    TelemetrySvc --> PG
    TelemetrySvc --> Redis
    DeviceSvc --> PG
    AlertSvc --> PG
    AlertSvc --> Redis
    WS --> Redis
    EmailSvc -->|SMTP/Log| ExternalEmail
    AlertSvc --> EmailSvc
    classDef external fill:#f9f,stroke:#333,stroke-width:2px;
    class ExternalEmail external;
```
