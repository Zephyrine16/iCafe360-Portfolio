# System Architecture — iCafe360

This document describes the verified system architecture of **iCafe360**. Components are categorized as **Implemented**, **Partially Implemented / In Transition**, or **Planned** so that proposed extensions are never confused with active behavior. For development methodology and attribution across the client, capstone team, AI coding agents, and my individual role, see [README.md](README.md) and [MY_CONTRIBUTIONS.md](MY_CONTRIBUTIONS.md).

---

## 1. High-Level System Architecture

iCafe360 is organized as a split monorepo with an independent Vue 3 TypeScript frontend (`frontend/`) and a Django 6 + Django REST Framework backend (`backend/`), deployed behind Nginx on a single Ubuntu Linux VM with local Redis and backed by external managed PostgreSQL.

```mermaid
flowchart TB
    subgraph Clients["Client Layer"]
        Cust["Customer Browser / Mobile Web (/)"]
        Staff["Staff Browser (/staff)"]
        Admin["Admin Browser (/admin)"]
    end

    subgraph Ingress["Web & Reverse Proxy Layer (Ubuntu VM)"]
        Nginx["Nginx (HTTPS / TLS 1.2+, Security Headers, Rate Zones)"]
        SPA["Compiled Vue 3 Static Bundle (Placeholder Web Root)"]
    end

    subgraph App["Application Layer (Loopback Only)"]
        Gunicorn["Gunicorn WSGI Workers (Loopback)"]
        Django["Django 6 + DRF API & Business Services"]
        KitchenW["Kitchen Recovery Worker (systemd)"]
        ImportW["Staff Import Worker (systemd)"]
        SettingsW["Settings Worker (systemd)"]
    end

    subgraph Data["Data & State Layer"]
        PG[("Managed PostgreSQL (TLS, Teammate-Managed)\nOrders, Catalog, Users, Audit, Inventory Holds")]
        Redis[("Local Redis on VM\nDB 0: Cache/Cart/Queue\nDB 1: Sessions/JWT Denylist\nDB 2: Rate Limits")]
    end

    subgraph External["External Integrations"]
        OpenAI["OpenAI Responses API\n(Corie Chatbot - Teammate-Led)"]
        Weather["Open-Meteo / Optional OpenWeatherMap"]
        Turnstile["Cloudflare Turnstile\n(Registration Protection)"]
    end

    Cust & Staff & Admin -->|HTTPS| Nginx
    Nginx -->|"Static / SPA Routes"| SPA
    Nginx -->|"/api/* & /api/chatbot/*"| Gunicorn
    Gunicorn --> Django
    Django --> PG
    Django --> Redis
    KitchenW & ImportW & SettingsW --> PG
    KitchenW & ImportW & SettingsW --> Redis
    Django -.-> OpenAI
    Django -.-> Weather
    Django -.-> Turnstile
```

*(Editable source: [diagrams/system-architecture.mmd](diagrams/system-architecture.mmd))*

---

## 2. Frontend–Backend Communication

A single Vue 3 SPA serves all three user portals using Vue Router navigation guards (`meta.requiresStaffAuth`, `meta.requiresAdminAuth`) and two Axios HTTP client configurations:

| Portal / Client | API Namespace | Authentication Mechanism | Key Conventions |
| --- | --- | --- | --- |
| **Customer Portal** (`apiClient.ts`) | `/api/v1/customer/`, `/api/auth/`, `/api/chatbot/` | Public catalog reads (unauthenticated); guest UUID via `X-Session-ID` header or customer JWT Bearer token | Retries transient errors, attaches `Idempotency-Key` on mutations, transforms `snake_case` ↔ `camelCase` per service |
| **Staff & Admin Portals** (`adminApiClient.ts`, re-exported as `staffApiClient.ts`) | `/api/v1/admin/`, `/api/token/` | HttpOnly JWT cookies (`withCredentials: true`) + CSRF protection + shared token refresh (Bearer also supported for tests/integrations) | **No `/api/v1/staff/` prefix** — staff and admin share `/api/v1/admin/` and are separated by DRF permission classes (`IsStaffUser` vs. `IsAdmin`) |

- **Public Catalog Contract:** Customer menu read endpoints (`GET /api/v1/customer/categories/`, `/menu-items/`, `/search/`, `/dietary-tags/`) are unauthenticated (`AllowAny`) and return complete JSON payloads with `Cache-Control: no-store`.
- **Live Updates:** Order tracking and staff queue screens rely primarily on **HTTP polling**. Optional Supabase Realtime listeners exist alongside polling but do not replace polling as the baseline transport.
- **Chatbot Streaming *(Teammate-Led)*:** `POST /api/chatbot/stream/` streams Server-Sent Events (`status`, `verified`, `token`, `final`) from the backend OpenAI orchestrator.

---

## 3. Backend Application Structure

The backend follows a layered **Views → Services → Models** separation where DRF views handle HTTP serialization/permissions and delegate business rules to service modules:

| Django App | Responsibility | Key Models / Modules | Status |
| --- | --- | --- | --- |
| `eye_dine` | Root URL routing, WSGI/ASGI, environment-split settings (`base`, `development`, `production`, `operations`, `testing_postgres`) | `urls.py`, `settings/production.py` | Implemented |
| `common` | Cross-cutting middleware, custom JWT/cookie auth, fail-closed throttling, HTTP idempotency receipts, Redis toolkit, health/metrics | `authentication.py`, `throttling.py`, `middleware.py`, `redis/*`, `health/*` | Implemented |
| `menu` | Catalog, categories, variants/modifiers, dietary/mood/weather/time tags, promotions, stock tracking, search popularity | `Category`, `MenuItem` (`MenuItemV2` alias), `MenuItemVariant`, `MenuItemInventory`, `Promotion` | Implemented |
| `cart` | Ephemeral Redis-backed cart (24h TTL), menu-versioned rendered payloads, atomic post-commit cart consumption | `cart/services.py`, `cart/api_views.py` | Implemented |
| `orders` | Checkout quotes, fulfillment/delivery zones, coupons, statutory discounts, transactional checkout, inventory holds, notifications, receipts | `Order`, `OrderItem`, `CheckoutIdentity`, `CheckoutInventoryHold`, `OrderContext`, `CustomerNotification` | Implemented *(legacy payment models in transition)* |
| `store` | Custom `User`, staff/admin auth & MFA, staff order state machine & projections, bulk staff imports, store/weather settings, audit logs, POS sales reports, analytics | `User`, `StaffProfile`, `StaffMFA`, `StaffOrderProjection`, `StaffImportJob`, `StoreSettings`, `AuditLog` | Implemented |
| `recommendation` | Multi-stage contextual recommendation pipeline, sessions/interactions, popularity affinities, offline ML ranking, async inference jobs *(ML scoring teammate-led)* | `RecommendationSession`, `Recommendation`, `RecommendationInteraction`, `PopularityAffinity`, `InferenceJob`, `recommendation/ml/*` | Implemented |
| `chatbot` | OpenAI Responses API café concierge ("Corie") with verified DB tool calling, SSE streaming, memory, abuse cooldowns *(teammate-led)* | `agent.py`, `tools.py`, `openai_client.py`, `state.py`, `memory.py`, `ChatRequestMemory` | Implemented |
| `inventory` | Legacy inventory tables dropped via migrations; app kept in `INSTALLED_APPS` only to replay historical migrations | No active runtime models | Retired |

---

## 4. API Request Lifecycle

Every API request traverses Nginx, Gunicorn, Django's 18-component middleware stack, DRF authentication/permissions/throttling, service-layer transactions, and post-commit cache/event hooks.

```mermaid
sequenceDiagram
    participant C as Vue 3 Client
    participant N as Nginx Reverse Proxy
    participant M as Django Middleware
    participant V as DRF View & Auth
    participant S as Service Layer
    participant DB as PostgreSQL
    participant R as Redis

    C->>N: HTTPS Request (/api/v1/...)
    N->>M: Proxy to Loopback Gunicorn
    M->>V: Middleware (CORS, Session, CSRF, MFA)
    V->>R: Check JWT Revocation (DB 1) & Throttle Counters (DB 2)
    V->>DB: Verify Active User, Credential Version & Role Permissions
    V->>S: Validate Payload & Call Service
    S->>DB: Atomic DB Writes & AuditLog
    DB-->>S: Commit
    S->>R: Post-Commit Cache Invalidation & Events (on_commit)
    S-->>V: Domain Result
    V-->>C: JSON Response (or Normalized Error Payload)
```

*(Editable source: [diagrams/backend-request-lifecycle.mmd](diagrams/backend-request-lifecycle.mmd))*

---

## 5. Database Interactions and Persistence Boundaries

- **PostgreSQL Only:** All environments (development, testing, staging, production) require PostgreSQL. Production settings enforce TLS, reject database administrator roles in favor of a least-privilege application runtime role, and isolate schema migrations onto a separate privileged operator connection.
- **ORM-Centric Business Logic:** Standard CRUD, filtering, and transactional workflows use the Django ORM (`select_related`, `prefetch_related`, `select_for_update`, `transaction.atomic`, `transaction.on_commit`). Raw SQL is limited to database migrations (such as PostgreSQL Row-Level Security grants) and operational verification scripts.
- **Immutable Order Snapshots:** `OrderItem` stores `price_at_purchase`, `item_name_at_purchase`, and variant/modifier snapshots so menu edits or price changes never alter historical orders or reports.
- **Soft Deletion:** Catalog and selected operational records support soft deletion (`objects` active-only manager vs. `all_objects` for admin/audit/order history).

---

## 6. Redis Integration

Redis is optional in local development (`USE_REDIS=false` falls back to process-local `LocMemCache`) and runs **locally on the Ubuntu VM** in the verified single-VM deployment (with production settings enforcing TLS/`rediss://` configuration), split across three logical databases derived from one base URL:

| Django Cache Alias | Redis DB | Primary Responsibility | Outage Policy |
| --- | ---: | --- | --- |
| `default` | 0 | Menu/category/recommendation caches (version-keyed), 24h shopping carts, rendered cart payloads, distributed leases, kitchen queue runtime state, staff import progress | **Graceful degradation:** reads fall back to PostgreSQL; durable DB markers retry projections |
| `sessions` | 1 | Django cache-backed sessions, JWT revocation denylist (JTI), one-time temporary credentials for queued staff imports | **Fail-closed for security:** JWT revocation checks return HTTP `503` if unreadable |
| `ratelimit` | 2 | Per-IP, per-session, and per-staff throttle counters | **Mixed policy:** staff login, password changes, and staff account management fail closed (`429`); browsing/ordering scopes fail open |

```mermaid
flowchart TB
    App["Django Web & Background Workers"]

    subgraph PG["PostgreSQL (Authoritative Durable Store)"]
        OrdersT["Orders, OrderItem Snapshots & OrderContext"]
        CatalogT["Categories, MenuItems, Variants, Tags, Promotions"]
        StockT["MenuItemInventory & CheckoutInventoryHold"]
        AuthT["Users, StaffProfile, StaffMFA, Credential Version"]
        AuditT["AuditLog & StaffOrderProjection Retry Markers"]
        JobsT["StaffImportJob, InferenceJob & POS Sales Records"]
    end

    subgraph RD["Local Redis on VM (Ephemeral Runtime State)"]
        DB0["DB 0 (default): Versioned Caches, 24h Carts, Locks, Kitchen Queue"]
        DB1["DB 1 (sessions): Sessions, JWT Denylist (Fail-Closed 503), One-Time Import Creds"]
        DB2["DB 2 (ratelimit): Throttle Counters (Fail-Closed Auth / Fail-Open Browsing)"]
    end

    App -->|"Transactional Writes & Row Locks"| PG
    App -->|"Fast Reads, Carts & Coordination"| RD
    AuditT -.->|"run_kitchen_worker Reconciles After Cache Outage"| DB0
```

*(Editable source: [diagrams/database-and-cache-overview.mmd](diagrams/database-and-cache-overview.mmd))*

---

## 7. Customer Order Processing Workflow

The client, a local café owner, specified that the ordering platform should not process in-app payments. The development team translated this client-defined business requirement into the ordering scope documented in ADR 0004. Checkout therefore validates availability and records pricing and order totals for fulfillment without initiating integrated payment processing (legacy payment models remain read-only pending cleanup migration).

```mermaid
flowchart TD
    Start["Customer Adds Items to Cart (Guest X-Session-ID or Auth User)"] --> Cart["Redis Cart Stored (24h TTL + SHA-256 Cart Revision)"]
    Cart --> Quote["Optional Checkout Quote (Fulfillment, Delivery Zone, Promotions, Coupons)"]
    Quote --> Submit["POST /api/v1/customer/orders/ (with Idempotency-Key)"]
    Submit --> Idem{"Existing Order for Key?"}
    Idem -->|"Yes, Same Payload Fingerprint"| Replay["Return Existing Order (Idempotent Replay)"]
    Idem -->|"Yes, Different Payload"| Conflict["Reject with HTTP 409 Conflict"]
    Idem -->|"No"| Tx["Begin @transaction.atomic"]
    Tx --> Checks["Validate Store Open, Intake Capacity, Menu/Variant Availability"]
    Checks --> Holds["Lock MenuItemInventory Rows in Stable ID Order & Reserve Stock"]
    Holds --> Create["Create Order + Immutable OrderItem Price/Name Snapshots + OrderContext"]
    Create --> Commit["Commit PostgreSQL Transaction"]
    Commit --> OnCommit["Post-Commit (on_commit): Lua Compare-and-Delete Cart, Enqueue Kitchen State, Invalidate Caches"]
    OnCommit --> Track["Customer Polls Order Status & Receives Notifications (No In-App Payment)"]
```

*(Editable source: [diagrams/customer-ordering-workflow.mmd](diagrams/customer-ordering-workflow.mmd))*

---

## 8. Staff and Admin Order Recording Workflow

Staff and administrators progress orders through `/api/v1/admin/orders/<pk>/status/`, backed by row-level locking, optimistic conflict checking, mandatory audit logging, and asynchronous projection recovery.

```mermaid
flowchart TD
    StaffReq["Staff Updates Order Status (target_status + expected_status)"] --> Lock["@transaction.atomic + SELECT ... FOR UPDATE on Order"]
    Lock --> Term{"Already Completed or Cancelled?"}
    Term -->|"Yes"| ErrTerm["Reject: OrderAlreadyTerminalError"]
    Term -->|"No"| Exp{"expected_status Matches Current DB Status?"}
    Exp -->|"No"| ErrConf["Record Telemetry & Reject: Status Conflict"]
    Exp -->|"Yes"| Trans{"Allowed in VALID_STAFF_ORDER_TRANSITIONS?"}
    Trans -->|"No"| ErrInv["Reject: InvalidStatusTransitionError"]
    Trans -->|"Yes"| Save["Update Order Status, Timestamps & Required AuditLog"]
    Save --> Proj["Upsert Durable StaffOrderProjection Marker in PostgreSQL"]
    Proj --> Commit["Commit Transaction"]
    Commit --> Sync["Post-Commit: Sync Redis Kitchen Queue, Clear Caches, Emit Events"]
    Sync -->|"Sync Succeeds"| ClearMarker["Delete StaffOrderProjection Marker"]
    Sync -->|"Redis Fails"| Retry["Marker Retained -> run_kitchen_worker Retries from Latest DB State"]
```

*(Editable source: [diagrams/staff-order-recording-workflow.mmd](diagrams/staff-order-recording-workflow.mmd))*

---

## 9. Deployment Architecture Summary

The verified deployment topology runs on a single Ubuntu 24.04 LTS Azure VM behind a static public IP, with Nginx terminating TLS, serving the built Vue SPA, and proxying `/api/` and `/api/chatbot/` traffic to loopback Gunicorn, while `systemd` supervises the web server and background Django workers (`run_kitchen_worker`, `run_staff_import_worker`, `run_settings_worker`), Redis runs locally on the VM, and managed PostgreSQL is hosted externally (administered by a backend teammate). See [DEPLOYMENT.md](DEPLOYMENT.md) and [diagrams/deployment-architecture.mmd](diagrams/deployment-architecture.mmd) for full details.

---

## 10. Implementation Status Matrix

| Category | Components |
| --- | --- |
| **Implemented** | Public customer catalog API (`no-store`); Redis-backed guest/user cart; transactional checkout with snapshots, idempotency, and inventory holds; staff locked order transitions & `StaffOrderProjection` recovery; admin catalog/staff/settings/audit/POS-sales portals; contextual recommendation pipeline *(ML scoring teammate-led)*; OpenAI Responses API chatbot "Corie" *(teammate-led)*; local VM Redis 3-DB integration; health/readiness/Prometheus endpoints; single-VM Ubuntu + Static IP + Nginx + Gunicorn + `systemd` deployment |
| **Partially Implemented / In Transition** | **Legacy payment cleanup (ADR 0004)** (following the client-defined no-in-app-payment requirement, online checkout initiation was removed, while legacy payment/refund models, the `payment_pending` enum value, and legacy webhook/refund views remain pending cleanup migration); **customer registration / Google OAuth / email change** (implemented behind default-`False` feature flags); **Supabase Realtime** (composables and DB publications exist alongside primary HTTP polling); **Docker Compose production packaging** (present in repo, not verified in production) |
| **Planned / Not Implemented** | Cross-worker WebSockets (Django Channels); automated multi-VM failover & verified automated backups; offline PWA order submission; multi-branch/multi-tenant restaurant support; live external Prometheus/Alertmanager scrape & alert-delivery pipeline |
