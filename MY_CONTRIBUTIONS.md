# My Individual Contributions — iCafe360

This document summarizes my role in **iCafe360**, an academic capstone project built by a **four-person team** for a local café. For the overall project overview and AI-assisted development disclosure, see [README.md](README.md).

---

## Summary of What I Did

- **Requirements & Workflow Direction:** Translated capstone goals and the client's no-in-app-payment policy (ADR 0004) into implementation instructions and workflow specifications for AI coding agents, focusing on customer ordering and staff/admin order recording.
- **Output Review & Integration:** Directed AI coding agents across backend and frontend components, reviewed generated outputs against expected workflows, and coordinated end-to-end integration across Customer, Staff, and Admin portals.
- **Testing & Verification:** Performed manual end-to-end testing across all three portals (Customer, Staff, and Admin) to verify user journeys and live behavior, and directed AI agents to run Linux command-line tests for Redis, Gunicorn, and Nginx.
- **Cloud Deployment & Operations:** Configured Azure NSG rules, SSH access, and the Azure static public IP directly; provisioned the Azure VM, set up HTTPS, and configured teammate IAM access in the Azure Portal with AI guidance; installed and configured local Redis on the VM using AI agents; directed AI agents for Nginx, Gunicorn, `systemd`, and TLS certificates; participated in manual deployments (shared with the other backend developer); and personally diagnosed an intermittent SSH timeout incident.

---

## Attribution & Scope Guide

| Label | Meaning in This Portfolio |
| --- | --- |
| **Direct Personal Execution** | Operations, testing, or diagnostics I performed myself (noting where Azure Portal steps used AI guidance). |
| **Requirements, Direction, Review & Integration** | Workflow specifications, output verification, and cross-component integration I provided while directing AI coding agents. |
| **AI-Agent-Assisted / Executed** | Application code, server configs, `systemd` units, TLS certificate issuance, and Linux service test commands generated or run by AI agents under my direction. |
| **Teammate-Led / Teammate-Managed** | Features or infrastructure led or operated by teammates (including Corie chatbot, ML recommendations, early foundation, and all PostgreSQL administration). |

- **Client-Defined Scope:** The no-in-app-payment requirement (documented in ADR 0004) was specified by the local café owner, not originated by me or the team.
- **Git History & Technical Scope:** Commits under my Git identity in the private repository reflect AI-assisted coordination rather than hand-written coding. My strongest conceptual familiarity is with REST APIs, backend workflows, and system architecture; my familiarity with frontend (Vue 3, TypeScript, Pinia) and database internals remains limited, and I never administered PostgreSQL.

---

## 1. Requirements, Workflow Direction, Review & Integration

- **Customer Ordering & Cart Workflows** (`backend/cart/`, `backend/orders/`): Defined guest (`X-Session-ID`) and authenticated cart-to-order workflows, translated the client-defined no-in-app-payment requirement into implementation specifications, reviewed checkout/tracking outputs, and coordinated frontend–backend integration (with shared teammate activity in cart/order modules; conceptual scope covers cart/checkout workflows and price snapshots rather than transactional locking or Redis Lua internals).
- **Staff & Admin Order Recording** (`backend/store/staff_orders.py`, `staff_projections.py`, `api_views.py`, `services.py`): Defined staff order-queue stages (`pending` → `confirmed` → `preparing` → `ready` → `served` → `completed`/`cancelled`), role boundaries under the shared `/api/v1/admin/` namespace, and audit-trail expectations; reviewed workflow behavior across staff and admin screens (with shared teammate direction in `staff_orders.py`; conceptual scope covers workflow states and audit trails rather than row locking or projection worker internals).
- **Backend Platform Services & Multi-Portal UI** (`backend/common/`, `backend/eye_dine/`, `frontend/src/features/`): Directed integration of Redis caching/throttling, cookie/JWT authentication with CSRF/MFA, health/readiness endpoints, and Customer/Staff/Admin SPA screens, verifying functional behavior against workflows (without claiming frontend engineering or database implementation depth).

---

## 2. Testing and Verification

| Testing Area | Attribution | Scope |
| --- | --- | --- |
| **End-to-End Portal Testing** | **Direct Personal Execution** | Manually tested workflows end-to-end across the Customer (`/`), Staff (`/staff`), and Admin (`/admin`) portals—verifying browsing, cart/checkout, order tracking, staff status transitions, availability toggles, and admin controls. |
| **Runtime Service Verification** | **AI-Agent-Executed** | Directed AI agents to run Linux command-line test cases verifying Redis, Gunicorn, and Nginx behavior. |

---

## 3. Cloud Deployment and Infrastructure

Full sanitized topology and troubleshooting details are documented in [DEPLOYMENT.md](DEPLOYMENT.md).

| Area | Attribution | Summary |
| --- | --- | --- |
| **Azure NSG Rules & SSH Access** | **Direct Personal Execution** | Configured Azure NSG inbound rules (public TCP 80/443, restricted TCP 22 allowlist, private internal ports) and SSH key-based access myself. |
| **Azure Static Public IP** | **Direct Personal Execution** | Configured the static public IP for the Azure VM myself. |
| **Azure VM, HTTPS & Teammate IAM** | **Direct Personal Execution *(with AI guidance)*** | Provisioned the Ubuntu 24.04 LTS VM, set up HTTPS, and configured Azure IAM/RBAC roles for teammates in the Azure Portal with AI guidance. |
| **SSH Timeout Diagnostics (Case 2)** | **Direct Personal Execution** | Diagnosed an intermittent SSH port 22 timeout across Azure Portal state, DNS resolution, TCP port 22 reachability, NSG source rules, and Azure Run Command (`ssh.service`). |
| **Manual Live Deployments** | **Direct Personal Execution *(Shared with Backend Teammate)*** | Deployments were manual; I contributed to running deployments alongside the other backend developer depending on who deployed. |
| **Local Redis on the VM** | **Directed / Configured Using AI Agents** | Installed and configured local Redis on the Ubuntu VM using AI agents. |
| **Nginx, Gunicorn, `systemd` & TLS Certificates** | **AI-Agent-Assisted / Executed** | Directed AI agents to write Nginx and Gunicorn configurations, configure `systemd` units (Gunicorn + background workers), issue TLS certificates, and remediate the stale-site deployment incident (Case 1). |
| **DNS Configuration** | **Teammate-Managed** | Configured by a teammate against the Azure VM's static public IP. |
| **Managed PostgreSQL & DB Operations** | **Teammate-Managed** | Provisioning, incoming SSL enforcement, TLS verification probes, database migrations, and staging DB diagnostics (Case 3) were handled entirely by the other backend developer. I never touched the database. |

*Note: Experimental Dockerfiles/Compose manifests and GitHub Actions workflow definitions in the repository were AI-agent-generated and are not claimed as verified production deployments.*

---

## 4. Teammate-Led Features and Client Scope

| Feature / Area | Attribution | Description & System Role |
| --- | --- | --- |
| **AI Café Concierge Chatbot ("Corie")** | **Teammate-Led** | OpenAI Responses API (`/v1/responses`) tool-calling concierge with SSE streaming, English/Tagalog/Taglish handling, memory recall, and safety guardrails (`backend/chatbot/`, `frontend/src/features/chatbot/`). |
| **ML Recommendation Scoring & Affinity Engine** | **Teammate-Led** | Contextual ranking pipeline, `pandas`/`numpy`/`scikit-learn` offline trainer/evaluator, basket analysis, and popularity affinity computation (`backend/recommendation/ml/`, `backend/recommendation/models.py`). |
| **DNS Configuration** | **Teammate-Managed** | Configured by a teammate against the VM's static public IP. |
| **Managed PostgreSQL Administration** | **Teammate-Managed** | All PostgreSQL provisioning, SSL enforcement, TLS verification, schema migrations, and database troubleshooting handled by the other backend developer. |
| **Early Project Foundation & Shared Backend Work** | **Teammate-Led / Shared** | Initial Django setup, early customer templates, menu catalog seed files, statutory discounts, receipt numbering, Supabase Realtime setup, shared cart/order/staff modules, and shared manual deployments. |
| **No-In-App-Payment Ordering Scope (ADR 0004)** | **Client-Defined Requirement** | Specified by the local café owner; removed online payment initiation while keeping order submission, customization, and fulfillment tracking. |
