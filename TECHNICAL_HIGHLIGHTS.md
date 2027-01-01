# Technical Highlights — iCafe360

This document highlights six verified backend and deployment patterns in **iCafe360**, pairing each system behavior summary with my actual role and scope. For the project overview, AI-assisted development methodology, and full teammate attribution, see [README.md](README.md) and [MY_CONTRIBUTIONS.md](MY_CONTRIBUTIONS.md).

---

## Highlight 1: Unified Employee API Namespace (`/api/v1/admin/`) with Role-Based Permissions

- **Problem Context:** Serving customers, café staff, and administrators from one backend and one SPA creates a risk of duplicated serializers, inconsistent authorization checks, and mismatched audit behavior if staff and admin endpoints are split across separate URL prefixes.
- **Relevant Files:** `backend/eye_dine/urls.py`, `backend/store/urls.py`, `backend/common/authentication.py`, `backend/common/employee_cookies.py`, `frontend/src/features/admin/services/adminApiClient.ts`.

### System Behavior
- Public and customer endpoints live under `/api/v1/customer/` (unauthenticated `AllowAny` catalog reads with `Cache-Control: no-store`, plus guest `X-Session-ID` or customer JWT flows).
- Both staff and admin endpoints share `/api/v1/admin/` (there is no `/api/v1/staff/` prefix).
- Authorization is enforced per endpoint using database-backed DRF permission classes (`IsStaffUser` vs. `IsAdmin`), checking live database role state rather than URL prefixes or cached role flags.
- Employee browser portals authenticate via HttpOnly JWT cookies with CSRF validation (with explicit Bearer credentials still supported for integrations/tests), paired with Redis-backed JWT JTI revocation checks.

### My Role & Scope
- Defined access boundaries for customers, staff, and administrators, directed backend role separation, coordinated frontend–backend portal integration, and manually verified access behavior end-to-end across all three portals.
- **Scope:** Conceptual familiarity with authentication vs. authorization and server-side permission enforcement (not custom JWT revocation or cookie/CSRF implementation internals).

---

## Highlight 2: Customer Cart-to-Order Workflow with Snapshots and Idempotency

- **Problem Context:** Online ordering systems must handle retried checkout requests without creating duplicate tickets, keep historical order prices accurate after menu edits, and separate temporary cart activity from committed order records—all within the client-defined no-in-app-payment scope.
- **Relevant Files:** `backend/cart/services.py`, `backend/orders/services.py`, `backend/orders/inventory_holds.py`, `backend/orders/models.py`, `docs/adr/0004-no-payment-handling-in-app.md`.

### System Behavior
- **Client-Defined No-In-App-Payment Scope (ADR 0004):** Following the local café owner's business requirement, checkout validates availability and records pricing and order totals for fulfillment without initiating in-app payment collection.
- **Ephemeral Cart (`backend/cart/services.py`):** Stores active carts in Redis (24-hour TTL) keyed by authenticated user ID or guest `X-Session-ID`, with menu-versioned rendered payloads and atomic post-commit cart cleanup via a Redis Lua compare-and-delete script (`consume_cart`).
- **Idempotent Checkout (`backend/orders/services.py`):** Uses an `Idempotency-Key` header and SHA-256 request-intent fingerprint to replay an identical retried order or reject a conflicting payload reuse with HTTP `409 Conflict`.
- **Immutable Snapshots & Stock Holds:** Inside `@transaction.atomic`, checkout validates availability, locks `MenuItemInventory` rows in stable ID order to reserve `CheckoutInventoryHold` records, and saves `OrderItem` rows with immutable `price_at_purchase`, `item_name_at_purchase`, and variant/modifier snapshots.

### My Role & Scope
- Defined guest and registered customer ordering workflows, translated the client-defined no-in-app-payment requirement (ADR 0004) into implementation specifications, reviewed behavior, coordinated cart-to-order integration, and manually tested checkout and tracking end-to-end.
- **Scope:** Conceptual familiarity with ephemeral carts vs. committed orders and purchase-time price snapshots (not transactional locking, idempotency fingerprinting, or Redis Lua internals).

---

## Highlight 3: Guarded Staff Order State Machine & Durable Projection Recovery

- **Problem Context:** During peak service hours, concurrent staff updates to the same order can cause conflicting status overwrites, and a temporary Redis interruption after a database write can leave the kitchen queue out of sync with PostgreSQL.
- **Relevant Files:** `backend/store/staff_orders.py` *(with shared teammate direction)*, `backend/store/staff_projections.py`, `backend/orders/management/commands/run_kitchen_worker.py`.

### System Behavior
- **Explicit State Machine:** `VALID_STAFF_ORDER_TRANSITIONS` defines allowed status progressions and blocks updates to terminal states (`completed`, `cancelled`).
- **Concurrency & Conflict Handling:** Inside `@transaction.atomic`, `update_staff_order()` locks the order row (`select_for_update`) and verifies `expected_status` against the latest database state, returning a conflict error if another actor changed the order first.
- **Mandatory Audit Trail:** Writes a required `AuditLog` entry inside the same transaction so audit failure rolls back the order status change.
- **Durable Recovery Marker (`StaffOrderProjection`):** Upserts a PostgreSQL retry marker inside the transaction; post-commit (`transaction.on_commit`), Django synchronizes the Redis kitchen queue and deletes the marker on success. If Redis fails, an independent `systemd` worker (`run_kitchen_worker`) retries synchronization from the authoritative database state.

### My Role & Scope
- Defined staff order-recording stages (`pending` → `confirmed` → `preparing` → `ready` → `served` → `completed`/`cancelled`) and audit expectations, coordinated integration across Staff and Admin portals (with shared teammate direction in `staff_orders.py`), and manually verified queue transitions end-to-end.
- **Scope:** Conceptual familiarity with status progressions, audit trails, and PostgreSQL as the source of truth (not row locking, `on_commit` hooks, or background projection worker internals).

---

## Highlight 4: Dual-Store Persistence & Local Redis Logical DB Separation

- **Problem Context:** Using one uniform failure policy for all cached data creates risk during a cache outage: public menu reads should degrade gracefully to PostgreSQL, while authentication revocation and login rate limits should fail safely.
- **Relevant Files:** `backend/eye_dine/settings/production.py`, `backend/common/redis/cache.py`, `backend/common/redis/invalidation.py`, `backend/common/throttling.py`.

### System Behavior
- In the verified deployment, **Redis runs locally on the Ubuntu VM** and derives three logical databases from one configured endpoint:
  - **DB 0 (`default`):** Version-keyed menu/recommendation caches, 24-hour carts, distributed leases, and kitchen queue state.
  - **DB 1 (`sessions`):** Sessions, JWT revocation denylist, and one-time temporary credentials for queued bulk staff imports.
  - **DB 2 (`ratelimit`):** Per-IP, per-session, and per-user throttle counters.
- **Selective Failure Behavior:** Ordinary catalog/recommendation reads fall back to PostgreSQL (**fail open**); JWT revocation checks return HTTP `503 Service Unavailable` when Redis is unreadable (**fail closed**); sensitive employee auth throttles fail closed (`429`), while browsing/ordering throttles fail open.
- **Local Development Mode:** Setting `USE_REDIS=false` falls back to Django's in-process `LocMemCache`.

### My Role & Scope
- Directed Redis caching and local-dev fallback integration, installed and configured **local Redis on the Ubuntu VM** using AI agents, and directed AI agents to run Linux verification tests on Redis.
- **Scope:** Conceptual familiarity with temporary Redis runtime state vs. durable PostgreSQL storage (not cache wrapper or fail-closed throttle internals; all managed PostgreSQL administration was handled by the backend teammate).

---

## Highlight 5: Single-VM Cloud Web Stack (Azure VM, Static IP, NSG, HTTPS, Nginx, Gunicorn, `systemd`)

- **Problem Context:** Development servers (`manage.py runserver`, `vite`) are not suitable for live internet traffic because they lack TLS termination, concurrent WSGI worker management, static asset serving, and automatic process supervision.
- **Relevant Files:** [DEPLOYMENT.md](DEPLOYMENT.md), `ops/deployment/nginx/icafe360.conf.template`, `backend/ops/monitoring/gunicorn.conf.py`, `ops/deployment/systemd/`, `backend/eye_dine/settings/production.py`.

### System Behavior
- **Verified Cloud Host:** Single Ubuntu 24.04 LTS Azure VM (`2 vCPU / 4 GiB RAM`) behind a configured **Azure static public IP**, DNS, and HTTPS, protected by Azure NSG rules exposing HTTP/HTTPS (`80`/`443`) publicly while restricting SSH (`22`) and keeping internal app/cache ports private.
- **Reverse Proxy (Nginx):** Terminates TLS 1.2/1.3, redirects HTTP to HTTPS, serves compiled Vue SPA static files (placeholder path: `/var/www/APP_ROOT/frontend`), adds security headers, applies edge rate zones, and proxies `/api/*` and `/api/chatbot/*` to loopback Gunicorn.
- **WSGI & Process Supervision (Gunicorn + `systemd`):** Gunicorn serves synchronous Python workers on loopback, supervised by `systemd` alongside background workers (`run_kitchen_worker`, `run_staff_import_worker`, `run_settings_worker`).
- **Data Tier & Unverified Extensions:** Local Redis on the VM and external managed PostgreSQL over TLS back the running stack. Docker Compose production packaging and multi-VM failover exist only as unverified repository artifacts.

### My Role & Scope
- **Configured Directly by Me:** Azure NSG rules, SSH access, and the Azure static public IP; plus manual deployment participation (shared with the other backend developer).
- **Configured in Azure Portal (with AI guidance):** Initial Ubuntu Linux VM provisioning, HTTPS setup, and teammate IAM access roles.
- **Directed / Executed via AI Agents:** Local Redis installation and configuration on the VM, Nginx and Gunicorn configuration files, `systemd` service units, TLS certificate issuance, and Linux command-line tests for Redis, Gunicorn, and Nginx.
- **Handled by Teammates:** DNS configuration; all managed PostgreSQL provisioning, SSL/TLS enforcement, migrations, and shared manual deployments (backend teammate).

---

## Highlight 6: Deployment Verification & Troubleshooting Case Studies

- **Problem Context:** Three operational incidents surfaced during deployment and testing: (1) a live site serving older assets despite an updated Git checkout on the VM, (2) intermittent SSH timeouts on port 22, and (3) staging database DNS resolution errors inside a network-restricted command sandbox.
- **Relevant Files:** [DEPLOYMENT.md](DEPLOYMENT.md) *(Sections 4 and 5)*, `backend/common/health/views.py`, `ops/deployment/release_metadata.py`.

### System Behavior
- **Release Layer Synchronization:** Separates Git source updates, compiled SPA bundle publication (placeholder: `/var/www/APP_ROOT/frontend`), Python dependency installation, release metadata updates, and `systemd` service restarts—verified externally via `/release.json` and `/api/health/ready/`.
- **Layered SSH Diagnostic Checklist:** Evaluates VM status and static public IP → DNS resolution → TCP port 22 reachability → NSG source IP rules → `sshd` status via Azure Run Command without widening port 22 to `Any`.
- **Database Connectivity & TLS Verification:** Distinguishes sandbox network blocks from invalid hostnames; managed PostgreSQL incoming SSL enforcement and isolated `verify-full` TLS probe tests confirm encrypted database transport.

### My Role & Scope
- **Case 2 (SSH Timeout Diagnostics — Personally Performed):** I executed the layer-by-layer diagnostics myself (`Resolve-DnsName`, `Test-NetConnection`, Azure Portal VM/IP and NSG verification, and Azure Run Command check of `ssh.service`).
- **Case 1 (Stale Public Site — AI-Agent-Executed Remediation):** An AI agent executed the Linux CLI rebuild, static publication, dependency sync, service restart, and release parity checks.
- **Case 3 (Staging DB DNS & PostgreSQL TLS — Backend Teammate):** Handled by the backend teammate responsible for managed PostgreSQL administration.
