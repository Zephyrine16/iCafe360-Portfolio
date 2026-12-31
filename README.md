# iCafe360

A single-restaurant web ordering, staff operations, and AI-assisted menu discovery platform built for a local café by a four-person capstone team.

> **Portfolio Note:** This repository is a sanitized public portfolio package documenting the architecture, workflows, deployment experience, and my individual contributions to iCafe360. The original source repository is private and is not published here to protect credentials, infrastructure details, partner café assets, and team-owned code.

---

## 1. Project Overview

iCafe360 combines customer food discovery with end-to-end restaurant order handling and operational visibility in one web application. Rather than acting only as a static digital menu or generic ordering form, iCafe360 pairs contextual food suggestions and an AI café concierge with guest/registered ordering, a live staff order queue, and an administrator management portal.

The client, a local café owner, specified that the ordering platform should not process in-app payments. This business requirement shaped the system's ordering workflow and is documented in ADR 0004. The platform therefore operates as a **no-in-app-payment ordering platform** focused on order submission, customization, and fulfillment tracking rather than integrated payment processing.

## 2. Problem Statement

Small cafés often face three connected operational problems:

1. **Decision friction for diners:** Customers browsing a wide menu of drinks, food items, variants, and add-ons often struggle to pick items that fit their budget, mood, weather, or dietary restrictions.
2. **Manual order handoff errors:** Taking customized orders informally creates ticket mistakes, outdated availability, and poor status visibility between customers and kitchen/counter staff.
3. **Fragmented management tools:** Café operators frequently manage menu availability, staff accounts, order records, and basic sales reports across disconnected spreadsheets or manual logs.

## 3. Project Objectives

- Reduce customer food-choice effort through contextual menu recommendations and conversational food discovery.
- Support both frictionless guest ordering (no account required) and registered customer accounts with saved preferences and order history.
- Give café staff a clear, reliable order queue with guarded status transitions, ticket customization details, and availability toggles.
- Give administrators centralized catalog management, staff account administration, audit logs, store/weather settings, and reporting.
- Deploy and operate the web application on a cloud Linux virtual machine with HTTPS, reverse-proxy routing, and process supervision.

## 4. Key Features

### Customer Portal (`/`)
- **Public Menu & Search:** Category browsing, item details, variants/add-ons, promotions, dietary/mood/weather/allergen filtering, and sales-ranked search autocomplete.
- **AI-Assisted Food Discovery *(Team-Led AI Components)*:**
  - Contextual recommendation pipeline factoring in mood, weather, time of day, budget, dietary restrictions, popularity, and order history.
  - Conversational AI café concierge (**Corie**) supporting natural-language discovery, cart edits, reorder previews, and checkout quote previews.
- **Cart & No-In-App-Payment Checkout:** Guest (`X-Session-ID`) or authenticated shopping cart, fulfillment options (dine-in serving area, takeout, delivery zones), quote calculation, idempotent order submission, and live order status tracking following the client-defined no-in-app-payment requirement.

### Staff Portal (`/staff`)
- **Order Queue Management:** Board and list views with HTTP polling, ticket customization snapshots, and guarded status progression (`pending` → `confirmed` → `preparing` → `ready` → `served` → `completed` or `cancelled`).
- **Menu Availability Controls:** Real-time item availability toggles to prevent orders for sold-out dishes.
- **Account Security:** Cookie-based employee authentication with CSRF protection, mandatory temporary-password reset on initial sign-in, and optional TOTP MFA.

### Administrator Portal (`/admin`)
- **Catalog & Operations:** Menu item, category, tag, promotion, and soft-delete recovery management.
- **Staff Administration:** Staff CRUD, role assignment (`staff` / `admin`), password resets, and CSV/XLSX bulk account import.
- **Oversight & Reporting:** Store hours and weather synchronization, audit log viewer and exports, operational history, POS sales report import/ledger, analytics charts, and recommendation engine configuration/diagnostics.

## 5. System Architecture Overview

iCafe360 uses a decoupled single-page application (SPA) frontend communicating over JSON REST APIs (plus Server-Sent Events for chatbot streaming) with a Django backend, backed by PostgreSQL for durable records and Redis for ephemeral runtime state.

```mermaid
flowchart LR
    Browser["Browser (Customer / Staff / Admin SPA)"] -->|HTTPS| Nginx["Nginx Reverse Proxy & Static Assets"]
    Nginx -->|"/ (Vue SPA)"| Static["Compiled Vue 3 Static Bundle"]
    Nginx -->|"/api/* & /chatbot/*"| Gunicorn["Gunicorn + Django REST API"]
    Gunicorn --> PG[("Managed PostgreSQL (Durable Data)")]
    Gunicorn --> Redis[("Redis (Cache, Cart, Sessions, Limits, Queue)")]
    Workers["Background Django Workers (systemd)"] --> PG
    Workers --> Redis
    Gunicorn -.->|"OpenAI Responses API & Weather APIs"| Ext["External APIs"]
```

For full component details, API lifecycle diagrams, and workflow breakdowns, see [ARCHITECTURE.md](ARCHITECTURE.md).

## 6. Technology Stack

> **Stack Scope:** The table below summarizes the project's verified system technology stack rather than an inventory of my personal technical proficiencies. See [MY_CONTRIBUTIONS.md](MY_CONTRIBUTIONS.md) for a clear breakdown of team, AI-agent, and individual responsibilities.

| Layer | Technologies Verified in Codebase | Purpose in iCafe360 |
| --- | --- | --- |
| **Backend API** | Python, Django 6, Django REST Framework, SimpleJWT | REST API endpoints, business rules, authentication, and server-side validation |
| **Database** | PostgreSQL (managed cloud PostgreSQL), Django ORM | Durable storage for orders, immutable price/name snapshots, catalog, accounts, and audit logs |
| **Runtime Cache & Coordination** | Redis (logical DBs 0, 1, 2) | Ephemeral shopping carts, versioned catalog caches, JWT revocation denylist, rate-limit counters, and kitchen queue state |
| **AI & ML *(Team-Led)*** | OpenAI Responses API (`requests` + SSE), `pandas`, `numpy`, `scikit-learn` | Conversational café concierge (Corie) and contextual recommendation scoring/affinity pipelines |
| **Frontend SPA** | Vue 3, TypeScript, Vite, Pinia, Vue Router, Tailwind CSS, Axios, ECharts | Single web application serving Customer, Staff, and Admin portals |
| **Deployment & Operations** | Microsoft Azure Linux VM (Ubuntu 24.04 LTS), Nginx, Gunicorn, `systemd`, Let's Encrypt/Certbot | Single-VM cloud hosting, HTTPS termination, reverse proxying, and worker supervision |
| **Testing & Quality Tooling** | `pytest`, Vitest, Playwright, MSW, Ruff, Black, Bandit, k6 | Automated backend, frontend, contract, security, and load testing suites |

## 7. My Individual Contributions

**No application code in iCafe360 was manually written by me.** The entire codebase—including backend services, frontend components, database migration files, and supporting implementation—was generated through AI coding agents under project direction. My Git identity appears throughout the private repository because I directed and coordinated AI coding agents, not because I manually programmed the underlying code.

I participated in engineering and system development through **AI-assisted implementation direction** and direct cloud portal operations:

- **Requirements, Workflows & Technical Direction:** Translated capstone objectives and client requirements into structured instructions for AI coding agents, defined application workflows and expected system behavior (focusing on customer ordering and staff/admin order recording), and participated in system-level technical decisions and requirements direction.
- **AI-Agent Coordination & Integration Oversight:** Directed AI agents to implement backend and frontend functionality across application components, reviewed generated outputs against expected workflows, and coordinated end-to-end component integration.
- **Conceptual Backend Familiarity vs. Limited Frontend/Database Depth:** I understand basic API and backend concepts—such as how REST APIs work, how frontend and backend components communicate, and the intended roles of Django REST Framework, PostgreSQL, Redis, Nginx, Gunicorn, and Docker. By contrast, my understanding of the generated frontend code and database/migration internals remains limited, and I do not claim manual programming proficiency, frontend engineering expertise, or database engineering expertise.
- **Direct Azure Portal Operations (with AI Guidance):** Personally performed four confirmed operations in the Microsoft Azure Portal: provisioning the initial Linux virtual machine, configuring DNS-related settings, setting up DNS and HTTPS, and configuring teammate IAM/access roles.
- **AI-Agent-Executed Infrastructure Operations:** Linux CLI operations, server/reverse-proxy configurations, deployment scripts, and managed PostgreSQL incoming SSL enforcement and TLS verification were handled by AI agents after instruction or authorization rather than performed personally by me.

See [MY_CONTRIBUTIONS.md](MY_CONTRIBUTIONS.md) for full contribution classifications and [TECHNICAL_HIGHLIGHTS.md](TECHNICAL_HIGHLIGHTS.md) for a project technical reference separating system behavior from my conceptual understanding.

## 8. Deployment and Infrastructure Overview

iCafe360's verified deployment runs on a **single Ubuntu 24.04 LTS cloud virtual machine on Microsoft Azure**:

- **Ingress & TLS:** Nginx handles HTTPS termination, redirects HTTP to HTTPS, serves the compiled Vue SPA static files, applies request bounds/security headers, and proxies `/api/` traffic to loopback Gunicorn.
- **Application & Background Processes:** Gunicorn serves the Django WSGI application on a private loopback interface behind Nginx, while `systemd` supervises Gunicorn alongside dedicated background management workers (kitchen projection recovery, staff bulk import, settings processing).
- **External Data Tier:** Managed PostgreSQL over TLS stores all durable application state; Redis handles ephemeral runtime caches, sessions, and rate-limit counters.
- **Network Restrictions:** Cloud Network Security Group (NSG) rules expose only HTTP/HTTPS (ports 80/443) publicly, restrict SSH (port 22) to specific source IPs with key-based authentication, and keep application and cache ports private to the VM.

Multi-VM failover and Docker Compose production packaging exist as later repository experiments/configs and are **not** claimed as verified production deployments. See [DEPLOYMENT.md](DEPLOYMENT.md) for the sanitized architecture and operational lessons.

## 9. Challenges and Technical Decisions

1. **Client-Defined No-In-App-Payment Scope (ADR 0004):** The client (a local café owner) specified that iCafe360 should not process in-app payments. The development team translated this business requirement into the platform's ordering scope (documented in ADR 0004), removing online checkout initiation while preserving legacy payment records read-only pending cleanup migration.
2. **PostgreSQL Durability vs. Redis Volatility:** Separating ephemeral state (24-hour shopping carts, response caches, rate-limit counters) in Redis from durable records (orders, immutable item price/name snapshots, audit trails, staff projection retry markers) in PostgreSQL ensures that a cache restart does not lose committed orders.
3. **Synchronizing Deployment Layers:** A live troubleshooting incident revealed that pulling the latest Git commit on a Linux VM does not update a served web app when Nginx serves an older compiled SPA directory and Gunicorn workers are still running with an older release environment. Resolving this required coordinating frontend builds, static asset publication, environment updates, service restarts, and release metadata verification.
4. **Engineering Discipline in AI-Assisted Development:** Generating a multi-portal system with AI coding agents accelerated delivery while highlighting the importance of verifying documentation against actual code, validating deployed artifacts, and maintaining clear boundaries between system complexity and personal hands-on proficiency.

## 10. Screenshots and Diagrams

- **Architecture & Workflow Diagrams:** Editable Mermaid sources live in [diagrams/](diagrams/README.md) and are rendered inline in [ARCHITECTURE.md](ARCHITECTURE.md) and [DEPLOYMENT.md](DEPLOYMENT.md).
- **Application Screenshots:** Because the original repository contains proprietary café catalog data and live deployment artifacts, existing screenshots were excluded. See [screenshots/README.md](screenshots/README.md) for the manual capture and sanitization checklist.

## 11. Project Status

| Area | Status | Notes |
| --- | --- | --- |
| Customer catalog, cart, checkout & tracking | **Implemented** | Guest & authenticated flows active; follows client-defined no-in-app-payment requirement |
| Staff order queue & admin management portals | **Implemented** | HTTP polling, guarded transitions, audit logging, bulk staff imports |
| AI recommendations & café concierge (Corie) | **Implemented (Team-Led)** | OpenAI Responses API + contextual scoring/affinity pipeline |
| Single-VM Ubuntu + Nginx + Gunicorn + `systemd` | **Verified Deployment** | Documented single-VM cloud setup with HTTPS and release checks |
| Legacy payment schema/endpoint retirement | **In Transition** | Client-defined no-in-app-payment scope documented in ADR 0004; legacy fields/endpoints awaiting cleanup migration |
| Customer self-registration / Google OAuth / email change | **Feature-Flagged** | Implemented behind environment flags defaulting to disabled |
| Multi-VM failover & Docker Compose production | **Unverified / Experimental** | Documented/packaged in repo, not verified in live production |
| Cross-worker WebSockets & offline PWA ordering | **Planned / Out of Scope** | Live updates use HTTP polling (with optional Supabase Realtime listeners) |

## 12. Acknowledgment of Team Collaboration

iCafe360 was developed collaboratively as an academic capstone project by a **four-person capstone team** for a local café. Key system capabilities—including the initial application foundation, early customer interface templates, the OpenAI-powered café concierge (**Corie**), and the machine-learning recommendation scoring models—were primarily led by teammates. The client (the local café owner) defined the no-in-app-payment business requirement that shaped the ordering scope. While the entire application codebase was generated through AI coding agents rather than manually written by me, this portfolio documents the verified system context while clearly separating client requirements, team-led features, AI-agent-generated implementation, and my actual role in requirements/workflow direction, AI-agent coordination, integration oversight, and confirmed Azure Portal operations.
