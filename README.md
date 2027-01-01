# iCafe360

A single-restaurant web ordering, staff operations, and AI-assisted menu discovery platform built for a local café by a four-person capstone team.

> **Portfolio & Development Note:** This repository is a sanitized public portfolio documenting the architecture, workflows, deployment, and my individual contributions to iCafe360. The original source repository remains private to protect credentials, infrastructure details, partner café assets, and team-owned code. **I directed AI coding agents to build the application and did not write the application code by hand.** My role focused on requirements, workflow direction, reviewing output, integration, end-to-end manual testing, and cloud deployment; teammate-led features and database administration are marked throughout.

---

## 1. Project Overview

iCafe360 combines customer food discovery with end-to-end restaurant order handling and operational visibility in one web application. Rather than acting only as a static digital menu or generic ordering form, iCafe360 pairs contextual food suggestions and an AI café concierge with guest/registered ordering, a live staff order queue, and an administrator management portal.

The client, a local café owner, specified that the ordering platform should not process in-app payments. This client-defined business requirement shaped the ordering workflow and is documented in ADR 0004. The platform therefore operates as a **no-in-app-payment ordering platform** focused on order submission, customization, and fulfillment tracking rather than integrated payment processing.

## 2. My Role and Contributions

My involvement in iCafe360 centered on turning project and client requirements into working user workflows, verifying the live system end-to-end, and configuring core cloud infrastructure:

- **Requirements & Workflow Direction:** Translated capstone objectives and the client-defined no-in-app-payment requirement into structured specifications for AI coding agents, defining expected behavior for customer ordering and staff/admin order recording.
- **Output Review & Integration:** Directed AI coding agents across backend and frontend components, reviewed generated outputs against expected workflows, and coordinated end-to-end integration across Customer, Staff, and Admin portals alongside teammate-led features.
- **Testing & Verification:** Performed manual end-to-end testing across all three portals (Customer, Staff, and Admin) to verify ordering, customization, queue transitions, and admin workflows, while directing AI agents to run Linux verification commands for Redis, Gunicorn, and Nginx test cases.
- **Cloud Deployment & Infrastructure:**
  - Configured **Azure Network Security Group (NSG) rules**, **SSH access**, and the **Azure static public IP** myself, and personally diagnosed an intermittent SSH timeout incident.
  - Provisioned the **Azure Linux VM**, set up **HTTPS**, and configured **teammate IAM access** in the Azure Portal with AI guidance (DNS was configured by a teammate).
  - Installed and configured **local Redis on the VM** using AI agents, and directed AI agents to generate Nginx and Gunicorn configurations, configure `systemd` service units, and issue TLS certificates.
  - Contributed to **manual live deployments** (shared with the other backend developer on the team).
- **Scope Boundaries:** My strongest conceptual familiarity is with REST APIs, backend workflows, and system architecture; my familiarity with frontend (Vue/TypeScript/Pinia) and database internals remains limited. All managed PostgreSQL administration (provisioning, SSL/TLS enforcement, migrations, and DB diagnostics) was handled by a backend teammate.

See [MY_CONTRIBUTIONS.md](MY_CONTRIBUTIONS.md) for a concise attribution breakdown and [TECHNICAL_HIGHLIGHTS.md](TECHNICAL_HIGHLIGHTS.md) for system design highlights.

## 3. Problem Statement

Small cafés often face three connected operational problems:

1. **Decision friction for diners:** Customers browsing a wide menu of drinks, food items, variants, and add-ons often struggle to pick items that fit their budget, mood, weather, or dietary restrictions.
2. **Manual order handoff errors:** Taking customized orders informally creates ticket mistakes, outdated availability, and poor status visibility between customers and kitchen/counter staff.
3. **Fragmented management tools:** Café operators frequently manage menu availability, staff accounts, order records, and basic sales reports across disconnected spreadsheets or manual logs.

## 4. Project Objectives

- Reduce customer food-choice effort through contextual menu recommendations and conversational food discovery.
- Support both frictionless guest ordering (no account required) and registered customer accounts with saved preferences and order history.
- Give café staff a clear, reliable order queue with guarded status transitions, ticket customization details, and availability toggles.
- Give administrators centralized catalog management, staff account administration, audit logs, store/weather settings, and reporting.
- Deploy and operate the web application on a cloud Linux virtual machine with HTTPS, reverse-proxy routing, and process supervision.

## 5. Key Features

### Customer Portal (`/`)
- **Public Menu & Search:** Category browsing, item details, variants/add-ons, promotions, dietary/mood/weather/allergen filtering, and sales-ranked search autocomplete.
- **AI-Assisted Food Discovery *(Teammate-Led)*:**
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

## 6. System Architecture Overview

iCafe360 uses a decoupled single-page application (SPA) frontend communicating over JSON REST APIs (plus Server-Sent Events for chatbot streaming) with a Django backend, backed by managed PostgreSQL for durable records and local Redis on the VM for ephemeral runtime state.

```mermaid
flowchart LR
    Browser["Browser (Customer / Staff / Admin SPA)"] -->|HTTPS| Nginx["Nginx Reverse Proxy & Static Assets"]
    Nginx -->|"/ (Vue SPA)"| Static["Compiled Vue 3 Static Bundle"]
    Nginx -->|"/api/* & /api/chatbot/*"| Gunicorn["Gunicorn + Django REST API"]
    Gunicorn --> PG[("Managed PostgreSQL (Teammate-Managed)")]
    Gunicorn --> Redis[("Local Redis on VM (Cache, Cart, Sessions, Limits, Queue)")]
    Workers["Background Django Workers (systemd)"] --> PG
    Workers --> Redis
    Gunicorn -.->|"OpenAI Responses API & Weather APIs"| Ext["External APIs"]
```

For full component details, API lifecycle diagrams, and workflow breakdowns, see [ARCHITECTURE.md](ARCHITECTURE.md).

## 7. Technology Stack

The table below summarizes the verified system stack across iCafe360. See [MY_CONTRIBUTIONS.md](MY_CONTRIBUTIONS.md) for individual and teammate responsibility boundaries.

| Layer | Technologies Verified in Codebase | Purpose in iCafe360 |
| --- | --- | --- |
| **Backend API** | Python, Django 6, Django REST Framework, SimpleJWT | REST API endpoints, business rules, authentication, and server-side validation |
| **Database *(Teammate-Managed)*** | PostgreSQL (managed cloud PostgreSQL), Django ORM | Durable storage for orders, immutable price/name snapshots, catalog, accounts, and audit logs |
| **Runtime Cache & Coordination** | Local Redis on VM (logical DBs 0, 1, 2) | Ephemeral shopping carts, versioned catalog caches, JWT revocation denylist, rate-limit counters, and kitchen queue state |
| **AI & ML *(Teammate-Led)*** | OpenAI Responses API (`requests` + SSE), `pandas`, `numpy`, `scikit-learn` | Conversational café concierge (Corie) and contextual recommendation scoring/affinity pipelines |
| **Frontend SPA** | Vue 3, TypeScript, Vite, Pinia, Vue Router, Tailwind CSS, Axios, ECharts | Single web application serving Customer, Staff, and Admin portals |
| **Deployment & Operations** | Microsoft Azure Linux VM (Ubuntu 24.04 LTS), Static Public IP, NSG, Nginx, Gunicorn, `systemd`, Let's Encrypt/Certbot | Single-VM cloud hosting, HTTPS termination, reverse proxying, and worker supervision |
| **Testing & Quality Tooling** | `pytest`, Vitest, Playwright, MSW, Ruff, Black, Bandit, k6 | Automated backend, frontend, contract, security, and load testing suites |

## 8. Deployment and Infrastructure Overview

iCafe360's verified deployment runs on a **single Ubuntu 24.04 LTS cloud virtual machine on Microsoft Azure** behind an Azure static public IP:

- **Ingress & TLS:** Nginx handles HTTPS termination, redirects HTTP to HTTPS, serves the compiled Vue SPA static files, applies request bounds/security headers, and proxies `/api/` and `/api/chatbot/` traffic to loopback Gunicorn.
- **Application & Background Processes:** Gunicorn serves the Django WSGI application on a private loopback interface behind Nginx, while `systemd` supervises Gunicorn alongside dedicated background management workers (kitchen projection recovery, staff bulk import, settings processing).
- **Data & Runtime State:** External managed PostgreSQL over TLS (administered by a backend teammate) stores all durable application state; Redis runs locally on the VM for ephemeral caches, sessions, and rate-limit counters.
- **Network Security:** Azure NSG rules expose only HTTP/HTTPS (ports 80/443) publicly, restrict SSH (port 22) to specific source IPs with key-based authentication, and keep application and cache ports private to the VM.
- **Manual Releases:** Live deployments are manual and shared between me and the other backend developer on the team.

Multi-VM failover and Docker Compose production packaging exist only as unverified repository experiments and are **not** claimed as production deployments. See [DEPLOYMENT.md](DEPLOYMENT.md) for the sanitized architecture, responsibility breakdown, and operational lessons.

## 9. Challenges and Technical Decisions

1. **Client-Defined No-In-App-Payment Scope (ADR 0004):** The local café owner specified that iCafe360 should not process in-app payments. The team translated this requirement into the platform's ordering scope (ADR 0004), removing online checkout initiation while leaving legacy payment records read-only pending cleanup migration.
2. **PostgreSQL Durability vs. Redis Volatility:** Separating ephemeral state (24-hour shopping carts, response caches, rate-limit counters) in local Redis from durable records (orders, immutable item price/name snapshots, audit trails, staff projection retry markers) in managed PostgreSQL ensures that a cache restart does not lose committed orders.
3. **Synchronizing Manual Deployment Layers:** A live incident showed that updating the Git checkout on the VM does not update the served site when Nginx serves an older compiled SPA directory and Gunicorn workers remain on an older release environment. Resolving this required coordinating frontend builds, static asset publication, dependency updates, service restarts, and `/release.json` + `/api/health/ready/` checks.
4. **End-to-End Verification Across Portals and Services:** Combining manual end-to-end testing across Customer, Staff, and Admin portals with targeted Linux checks on Redis, Gunicorn, and Nginx caught integration mismatches between generated code, server configuration, and live behavior.

## 10. Architecture and Workflow Diagrams

Editable Mermaid sources live in [diagrams/](diagrams/README.md) and are rendered inline across [ARCHITECTURE.md](ARCHITECTURE.md) and [DEPLOYMENT.md](DEPLOYMENT.md).

## 11. Project Status

| Area | Status | Notes |
| --- | --- | --- |
| Customer catalog, cart, checkout & tracking | **Implemented** | Guest & authenticated flows active; follows client-defined no-in-app-payment requirement |
| Staff order queue & admin management portals | **Implemented** | HTTP polling, guarded transitions, audit logging, bulk staff imports |
| AI recommendations & café concierge (Corie) | **Implemented (Teammate-Led)** | OpenAI Responses API + contextual scoring/affinity pipeline |
| Single-VM Ubuntu + Static IP + Nginx + Gunicorn + `systemd` | **Verified Deployment** | Documented single-VM cloud setup with HTTPS, local Redis, and manual release checks |
| Legacy payment schema/endpoint retirement | **In Transition** | Client-defined no-in-app-payment scope documented in ADR 0004; legacy fields/endpoints awaiting cleanup migration |
| Customer self-registration / Google OAuth / email change | **Feature-Flagged** | Implemented behind environment flags defaulting to disabled |
| Multi-VM failover & Docker Compose production | **Unverified / Experimental** | Documented/packaged in repo, not verified in live production |
| Cross-worker WebSockets & offline PWA ordering | **Planned / Out of Scope** | Live updates use HTTP polling (with optional Supabase Realtime listeners) |

## 12. Team Collaboration

iCafe360 was built collaboratively as an academic capstone project by a **four-person capstone team** for a local café. Teammates led major system components—including the OpenAI-powered café concierge (**Corie**), the machine-learning recommendation scoring models and affinity engine, the initial application foundation and early customer templates, DNS configuration, and all managed PostgreSQL database setup and administration—while sharing manual deployments and selected staff/order workflows. The local café owner established the no-in-app-payment business requirement that shaped checkout scope.
