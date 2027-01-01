# Architecture & Workflow Diagrams — iCafe360

All diagrams are stored as editable **Mermaid** (`.mmd`) source files and reflect only verified components in the iCafe360 repository.

| File | Description |
| --- | --- |
| [system-architecture.mmd](system-architecture.mmd) | High-level system architecture across Vue 3 SPA, Nginx, Gunicorn/Django, `systemd` workers, PostgreSQL, Redis, and external APIs |
| [backend-request-lifecycle.mmd](backend-request-lifecycle.mmd) | End-to-end API request flow through Nginx, Django middleware, DRF auth/throttling, service transactions, and `on_commit` hooks |
| [customer-ordering-workflow.mmd](customer-ordering-workflow.mmd) | Customer cart-to-order flow with idempotency checks, stock holds, immutable snapshots, and no-in-app-payment checkout |
| [staff-order-recording-workflow.mmd](staff-order-recording-workflow.mmd) | Staff order status progression with row locking, conflict checking, mandatory audit trail, and `StaffOrderProjection` recovery |
| [database-and-cache-overview.mmd](database-and-cache-overview.mmd) | Persistence boundary between durable managed PostgreSQL tables and ephemeral local VM Redis DBs 0, 1, and 2 |
| [deployment-architecture.mmd](deployment-architecture.mmd) | Sanitized single-VM Azure Ubuntu deployment topology (Static Public IP, NSG, Nginx, Gunicorn, `systemd`, local Redis, and managed PostgreSQL) |
