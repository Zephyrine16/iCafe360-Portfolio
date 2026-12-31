# Technical Highlights — iCafe360 (Project Technical Reference)

This document serves as an **accurate technical project reference and interview preparation guide** covering six verified backend and infrastructure patterns in **iCafe360**.

> **Reference Scope:** **No application code in iCafe360 was manually written by me.** The entire codebase (backend, frontend, database migrations, and configuration artifacts) was generated through AI coding agents under project and team direction within a four-person capstone team. Each highlight below strictly separates **(A) System Behavior**, **(B) My Conceptual Understanding**, **(C) AI-Generated Implementation / AI-Agent-Executed Operations**, and **(D) Learning Requirements** so that verified system capabilities are never mistaken for manual programming or independent technical proficiency.

---

## Highlight 1: Unified Employee API Namespace (`/api/v1/admin/`) with Role-Based Permissions

- **Problem Context:** Serving customers, café staff, and administrators from one backend and one SPA creates a risk of duplicated serializers, inconsistent authorization checks, and mismatched audit behavior if staff and admin endpoints are split across separate URL prefixes.
- **Relevant Files:** `backend/eye_dine/urls.py`, `backend/store/urls.py`, `backend/common/authentication.py`, `backend/common/employee_cookies.py`, `frontend/src/features/admin/services/adminApiClient.ts`.

### A. System Behavior
- Public and customer endpoints live under `/api/v1/customer/` (unauthenticated `AllowAny` catalog reads with `Cache-Control: no-store`, plus guest `X-Session-ID` or customer JWT flows).
- Both staff and admin endpoints share `/api/v1/admin/` (there is no `/api/v1/staff/` prefix).
- Authorization is enforced per endpoint using database-backed DRF permission classes (`IsStaffUser` vs. `IsAdmin`), checking live database role state rather than URL prefixes or cached role flags.
- Employee browser portals authenticate via HttpOnly JWT cookies with CSRF validation (with explicit Bearer credentials still supported for integrations/tests), paired with Redis-backed JWT JTI revocation checks.

### B. My Conceptual Understanding
At a general level, I understand the difference between authentication (identifying a user) and authorization (checking what that user is allowed to do), why hiding frontend routes is not real security, and why customer and employee API permissions must be enforced on the backend.

### C. AI-Generated Implementation
- **My involvement (Requirements and Workflow Direction):** Defined expected access boundaries for customers, staff, and administrators, instructed AI coding agents to enforce role separation on the backend, and coordinated frontend–backend portal integration.
- **AI-generated code:** No code in these modules was manually written by me. AI agents generated the URL routing, `IsStaffUser`/`IsAdmin` permission classes, `DenylistCheckingJWTAuthentication`, Redis JWT revocation checks, and HttpOnly cookie/CSRF handling under direction; I cannot manually reproduce these custom authentication or revocation internals.

### D. Learning Requirements
- Study how Django REST Framework evaluates `authentication_classes` and `permission_classes` per request.
- Study JWT structure, server-side revocation denylists, `HttpOnly`/`Secure`/`SameSite` cookies, and CSRF token verification.
- **Interview Discussion Prompts:** What is the difference between authentication and authorization? Why shouldn't an app rely solely on frontend route guards for admin security?

---

## Highlight 2: Customer Cart-to-Order Workflow with Snapshots and Idempotency

- **Problem Context:** Online ordering systems must handle retried checkout requests without creating duplicate tickets, keep historical order prices accurate after menu edits, and separate temporary cart activity from committed order records—all within the client-defined no-in-app-payment scope.
- **Relevant Files:** `backend/cart/services.py`, `backend/orders/services.py`, `backend/orders/inventory_holds.py`, `backend/orders/models.py`, `docs/adr/0004-no-payment-handling-in-app.md`.

### A. System Behavior
- **Client-Defined No-In-App-Payment Scope (ADR 0004):** Following the local café owner's business requirement, checkout validates availability and records pricing and order totals for fulfillment without initiating in-app payment collection.
- **Ephemeral Cart (`backend/cart/services.py`):** Stores active carts in Redis (24-hour TTL) keyed by authenticated user ID or guest `X-Session-ID`, with menu-versioned rendered payloads and atomic post-commit cart cleanup via a Redis Lua compare-and-delete script (`consume_cart`).
- **Idempotent Checkout (`backend/orders/services.py`):** Uses an `Idempotency-Key` header and SHA-256 request-intent fingerprint to replay an identical retried order or reject a conflicting payload reuse with HTTP `409 Conflict`.
- **Immutable Snapshots & Stock Holds:** Inside `@transaction.atomic`, checkout validates availability, locks `MenuItemInventory` rows in stable ID order to reserve `CheckoutInventoryHold` records, and saves `OrderItem` rows with immutable `price_at_purchase`, `item_name_at_purchase`, and variant/modifier snapshots.

### B. My Conceptual Understanding
At a general level, I understand how a cart API connects to an order-submission endpoint, why temporary carts fit a cache while placed orders belong in a relational database, and why saving purchased item prices prevents later menu updates from changing old order totals.

### C. AI-Generated Implementation
- **My involvement (Requirements and Workflow Direction):** Defined expected guest and registered customer ordering workflows, translated the client-defined no-in-app-payment requirement (ADR 0004) into instructions for AI agents, reviewed workflow outputs, and coordinated cart-to-order integration.
- **AI-generated code:** No code in these modules was manually written by me. AI agents generated the `@transaction.atomic` checkout boundaries, SHA-256 idempotency fingerprinting, Redis Lua compare-and-delete cart cleanup, and deadlock-ordered inventory hold locking under direction; I do not claim manual implementation ability for transactional checkout or concurrency internals.

### D. Learning Requirements
- Study Django `@transaction.atomic`, `transaction.on_commit()`, and database rollback behavior.
- Study how `Idempotency-Key` headers and HTTP status codes (`201`, `400`, `409`) prevent duplicate writes.
- Practice writing a simple DRF order-creation endpoint and basic tests by hand without AI generation.
- **Interview Discussion Prompts:** Why save `price_at_purchase` on an order item instead of only reading `MenuItem.price`? Conceptually, why store uncommitted carts in Redis and placed orders in PostgreSQL?

---

## Highlight 3: Guarded Staff Order State Machine & Durable Projection Recovery

- **Problem Context:** During peak service hours, concurrent staff updates to the same order can cause conflicting status overwrites, and a temporary Redis interruption after a database write can leave the kitchen queue out of sync with PostgreSQL.
- **Relevant Files:** `backend/store/staff_orders.py` *(AI-agent-generated under my direction with shared teammate activity)*, `backend/store/staff_projections.py`, `backend/orders/management/commands/run_kitchen_worker.py`.

### A. System Behavior
- **Explicit State Machine:** `VALID_STAFF_ORDER_TRANSITIONS` defines allowed status progressions and blocks updates to terminal states (`completed`, `cancelled`).
- **Concurrency & Conflict Handling:** Inside `@transaction.atomic`, `update_staff_order()` locks the order row (`select_for_update`) and verifies `expected_status` against the latest database state, returning a conflict error if another actor changed the order first.
- **Mandatory Audit Trail:** Writes a required `AuditLog` entry inside the same transaction so audit failure rolls back the order status change.
- **Durable Recovery Marker (`StaffOrderProjection`):** Upserts a PostgreSQL retry marker inside the transaction; post-commit (`transaction.on_commit`), Django synchronizes the Redis kitchen queue and deletes the marker on success. If Redis fails, an independent `systemd` worker (`run_kitchen_worker`) retries synchronization from the authoritative database state.

### B. My Conceptual Understanding
At a general level, I understand the staff order workflow stages (`pending` → `confirmed` → `preparing` → `ready` → `served` → `completed`/`cancelled`), why recording an audit trail helps accountability, and the basic idea of keeping PostgreSQL as the reliable source of truth when a cache is temporarily unavailable.

### C. AI-Generated Implementation
- **My involvement (Requirements and Workflow Direction):** Provided staff order-recording workflow specifications, status progression expectations, and audit logging requests, directed AI agents to generate the staff order endpoints, and reviewed workflow behavior across components (with shared teammate direction in `staff_orders.py`).
- **AI-generated code:** No code in these modules was manually written by me. AI agents generated the PostgreSQL row locking (`select_for_update`), `expected_status` conflict logic, transactional `AuditLog` rollback behavior, `StaffOrderProjection` retry markers, and `run_kitchen_worker` background recovery loop; I do not claim manual implementation ability for database locking or background worker code.

### D. Learning Requirements
- Study optimistic concurrency (`expected_status`) vs. pessimistic row locking (`SELECT ... FOR UPDATE`).
- Study why cache updates run inside `transaction.on_commit()` instead of inside an open database transaction.
- Study how Django management commands operate as long-lived background worker processes.
- **Interview Discussion Prompts:** Why is it important to prevent invalid status transitions (such as editing a cancelled order)? Why should a relational database remain the source of truth rather than a cache?

---

## Highlight 4: Dual-Store Persistence & Redis Logical DB Separation

- **Problem Context:** Using one uniform failure policy for all cached data creates risk during a Redis outage: public menu reads should ideally degrade gracefully to PostgreSQL, while authentication revocation and login rate limits should fail safely.
- **Relevant Files:** `backend/eye_dine/settings/production.py`, `backend/common/redis/cache.py`, `backend/common/redis/invalidation.py`, `backend/common/throttling.py`, `REDIS_DEVELOPMENT_USAGE.md`.

### A. System Behavior
- Production derives three logical Redis databases from one TLS (`rediss://`) endpoint:
  - **DB 0 (`default`):** Version-keyed menu/recommendation caches, 24-hour carts, distributed leases, and kitchen queue state.
  - **DB 1 (`sessions`):** Sessions, JWT revocation denylist, and one-time temporary credentials for queued bulk staff imports.
  - **DB 2 (`ratelimit`):** Per-IP, per-session, and per-user throttle counters.
- **Selective Failure Behavior:** Ordinary catalog/recommendation reads fall back to PostgreSQL (**fail open**); JWT revocation checks return HTTP `503 Service Unavailable` when Redis is unreadable (**fail closed**); sensitive employee auth throttles fail closed (`429`), while browsing/ordering throttles fail open.
- **Local Development Mode:** Setting `USE_REDIS=false` falls back to Django's in-process `LocMemCache`.

### B. My Conceptual Understanding
At a general level, I understand what Redis is intended for in a web application (fast temporary storage for caches, sessions, and rate-limit counters) compared to PostgreSQL (permanent structured data like orders).

### C. AI-Generated Implementation
- **My involvement (Requirements and Workflow Direction):** Understood the intended role of Redis for caching and runtime state and instructed AI coding agents to configure Redis for production alongside a simpler local development fallback.
- **AI-generated code:** No code in these modules was manually written by me. AI agents generated the 3-DB production Redis settings, `safe_cache_*` wrappers, version-key invalidation helpers, and fail-open/fail-closed DRF throttle classes; I do not claim independent proficiency in Redis architecture, connection pooling, or fail-closed throttling implementation.

### D. Learning Requirements
- Study why process-local `LocMemCache` cannot share state across multiple Gunicorn or background worker processes.
- Study fail-open vs. fail-closed security trade-offs, cache TTLs, and version-key invalidation.
- Practice basic Redis CLI inspection locally.
- **Interview Discussion Prompts:** What is the general difference between PostgreSQL and Redis in a web stack? Why is an in-process memory cache not enough when running multiple backend workers?

---

## Highlight 5: Single-VM Cloud Web Stack (Azure VM, HTTPS, Nginx, Gunicorn, `systemd`)

- **Problem Context:** Development servers (`manage.py runserver`, `vite`) are not designed for live internet traffic because they lack production TLS termination, concurrent WSGI worker management, static asset serving, and automatic service restarts.
- **Relevant Files:** [DEPLOYMENT.md](DEPLOYMENT.md), `ops/deployment/nginx/icafe360.conf.template`, `backend/ops/monitoring/gunicorn.conf.py`, `ops/deployment/systemd/`, `backend/eye_dine/settings/production.py`.

### A. System Behavior
- **Verified Cloud Host:** Single Ubuntu 24.04 LTS virtual machine on Microsoft Azure (`2 vCPU / 4 GiB RAM`) with DNS and HTTPS configured, paired with project Network Security Group (NSG) rules exposing HTTP/HTTPS (`80`/`443`) publicly while keeping SSH restricted and internal application and cache ports off the public internet.
- **Reverse Proxy (Nginx):** Terminates TLS 1.2/1.3, redirects HTTP to HTTPS, serves compiled Vue SPA static files (neutral placeholder path: `/var/www/APP_ROOT/frontend`), adds standard security headers, applies edge rate zones, and proxies `/api/*` to loopback Gunicorn.
- **WSGI & Process Supervision (Gunicorn + `systemd`):** Gunicorn serves synchronous Python workers on a private loopback interface, supervised by `systemd` alongside dedicated background workers (`run_kitchen_worker`, `run_staff_import_worker`, `run_settings_worker`).
- **Data Tier & Unverified Extensions:** Managed cloud PostgreSQL over TLS and Redis back the running single-VM stack. Docker Compose production packaging and multi-VM failover exist only as unverified repository artifacts and are not production-ready.

### B. My Conceptual Understanding
I understand the general purpose of each layer in the stack (DNS resolves the hostname, Nginx handles HTTPS/static files and forwards API requests, Gunicorn runs the Python web app, `systemd` keeps services running) and can walk through the four Azure Portal operations I personally performed.

### C. Direct Portal Operations, AI-Generated Artifacts & AI-Agent-Executed Operations
- **Direct Configuration and Operations (personally performed via Azure Portal, with AI guidance):**
  1. Provisioned the initial Azure Linux virtual machine.
  2. Configured DNS-related settings.
  3. Set up DNS and HTTPS.
  4. Configured Azure IAM/access roles for teammates.
- **AI-Assisted Implementation (Generated Artifacts — Not Manually Written by Me):** AI coding agents generated the Nginx templates, Gunicorn configs, `systemd` unit files, `settings/production.py` startup checks, deployment scripts, and unverified Dockerfiles/Compose manifests under my direction.
- **AI-Agent-Executed Operations (Runtime Actions):** AI agents executed Linux CLI commands and applied server/service configurations on the VM during deployment sessions, and configured managed PostgreSQL incoming SSL enforcement after I instructed the agent to handle it. NSG configuration is documented as project-level / AI-assisted infrastructure rather than a confirmed personal accomplishment.

### D. Learning Requirements
- Practice writing a minimal Nginx reverse-proxy config and validating it with `nginx -t` on a local Linux VM.
- Practice supervising processes with `systemd` (`systemctl`, `journalctl`) and configuring Gunicorn flags (`bind`, `workers`, `timeout`).
- Study Azure NSG inbound/outbound rule evaluation and Docker/Docker Compose fundamentals.
- **Interview Discussion Prompts:** Which Azure Portal tasks did you personally perform? At a general level, why does a Django deployment place Nginx in front of Gunicorn?

---

## Highlight 6: Deployment Verification & Troubleshooting Case Studies

- **Problem Context:** Three real operational issues surfaced during deployment and testing: (1) a live site serving older assets despite an updated Git checkout on the VM, (2) intermittent SSH timeouts on port 22, and (3) staging database DNS resolution errors inside a network-restricted command sandbox.
- **Relevant Files:** [DEPLOYMENT.md](DEPLOYMENT.md) *(Sections 4 and 5)*, `backend/common/health/views.py`, `ops/deployment/release_metadata.py`.

### A. System Behavior
- **Release Layer Synchronization:** Separates Git source updates, compiled SPA bundle publication (neutral placeholder: `/var/www/APP_ROOT/frontend`), Python dependency installation, release metadata updates, and `systemd` service restarts—verified externally via `/release.json` and `/api/health/ready/`.
- **Layered SSH Diagnostic Checklist:** Evaluates VM status → DNS resolution → TCP port 22 reachability → NSG source IP rules → `sshd` status via Azure Run Command without widening port 22 to `Any`.
- **Database Connectivity & TLS Verification:** Distinguishes sandbox network blocks from actual DNS failures; managed PostgreSQL incoming SSL enforcement and isolated `verify-full` TLS probe tests confirm encrypted database transport.

### B. My Conceptual Understanding
At a general level, I understand that updating a Git repository on a server does not automatically refresh built frontend assets or running backend processes, and that connectivity issues are diagnosed across distinct layers (DNS, network/firewall rules, and host services).

### C. AI-Agent-Executed Operations
- **My involvement:** Identified project deployment/testing blockers and instructed AI agents to remediate the stale release and handle database SSL enforcement and TLS verification.
- **AI-agent-executed operations:** AI agents executed the Linux CLI rebuild/restart commands on the VM, performed the SSH/PowerShell/Run-Command diagnostics and NSG inspections, configured incoming SSL enforcement on the managed PostgreSQL dashboard under my instruction, and ran the isolated TLS probe tests. None of these scripts, diagnostic commands, or database security settings were manually written or executed by me.

### D. Learning Requirements
- Practice running connectivity and server diagnostic commands independently (`Resolve-DnsName`, `Test-NetConnection`, `ssh -vvv`, `curl -I`, `systemctl status`, `journalctl`).
- Study the differences between `Connection timed out`, `Connection refused`, and `Permission denied (publickey)`.
- Study liveness (`/api/health/live/`) vs. readiness (`/api/health/ready/`) health probes.
- **Interview Discussion Prompts:** If `git pull` succeeded on a server, why might users still see an older version of a web app? Conceptually, why is an `/api/health/ready/` check useful after deployment?
