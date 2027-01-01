# Deployment and Infrastructure Overview — iCafe360

This document summarizes the **verified single-VM Linux cloud deployment architecture** used for iCafe360, the responsibility breakdown across team members and AI agents, and operational troubleshooting lessons encountered.

> **Scope & Sanitization Notice:**
> - All public/private IP addresses, domain names, cloud subscription IDs, exact server regions, resource names, usernames, SSH keys, and credentials have been omitted. Filesystem paths such as `/var/www/APP_ROOT/frontend` are neutral placeholders rather than actual production paths.
> - Only the single-VM Azure Linux setup below is a **verified deployment**. Multi-VM failover and Docker Compose production packaging exist only as unverified repository experiments. See [README.md](README.md) and [MY_CONTRIBUTIONS.md](MY_CONTRIBUTIONS.md) for overall project methodology and attribution.

---

## 1. Verified Deployment Topology

iCafe360 runs on a **single Ubuntu 24.04 LTS (x64) virtual machine on Microsoft Azure** (`2 vCPU / 4 GiB RAM`) behind an **Azure static public IP**, with **Redis running locally on the VM** and an external **managed PostgreSQL** database over TLS administered by a backend teammate.

```mermaid
flowchart TB
    Internet["Internet Clients (HTTPS :443 / HTTP :80)"] --> StaticIP["Azure Static Public IP & DNS"]
    StaticIP --> NSG["Azure Network Security Group\nAllow TCP 80/443 (Public)\nAllow TCP 22 (Restricted Source Allowlist)\nBlock Internal App & Cache Ports Publicly"]
    AdminPC["Operator Workstation (SSH Key Auth)"] -->|"TCP 22 (Restricted)"| NSG

    subgraph VM["Single Azure Linux VM (Ubuntu 24.04 LTS)"]
        Nginx["Nginx\nTLS 1.2/1.3, HTTP to HTTPS Redirect,\nSecurity Headers & Rate Zones"]
        Nginx -->|"/"| Dist["Published Vue SPA Static Files\n(/var/www/APP_ROOT/frontend - placeholder)"]
        Nginx -->|"/api/* & /api/chatbot/*"| Gunicorn["Gunicorn WSGI (systemd)\nLoopback Interface (sync workers)"]
        Gunicorn --> Django["Django Production Settings\n(DEBUG=False, Fail-Closed)"]
        Kitchen["systemd: kitchen worker\n(run_kitchen_worker)"]
        Imports["systemd: import worker\n(run_staff_import_worker)"]
        SettingsW["systemd: settings worker\n(run_settings_worker)"]
        Redis["Local Redis Service (VM)\nLoopback / TLS, DB 0/1/2"]
    end

    NSG --> Nginx
    Django & Kitchen & Imports & SettingsW --> Redis
    Django & Kitchen & Imports & SettingsW -->|"PostgreSQL over TLS"| PG[("Managed Cloud PostgreSQL\n(Teammate-Managed, Least-Privilege App Role)")]
```

*(Editable source: [diagrams/deployment-architecture.mmd](diagrams/deployment-architecture.mmd))*

---

## 2. Responsibility and Execution Breakdown

| Deployment Area | Attribution | Execution Details |
| --- | --- | --- |
| **Azure NSG Rules & SSH Access** | **Direct Personal Execution** | Configured Azure NSG inbound rules (public TCP 80/443, restricted TCP 22 allowlist, private internal ports) and SSH key-based access myself. |
| **Azure Static Public IP** | **Direct Personal Execution** | Configured the static public IP for the Azure VM myself. |
| **Azure VM Provisioning, HTTPS & Teammate IAM** | **Direct Personal Execution *(with AI guidance)*** | Provisioned the Ubuntu Linux VM, set up HTTPS, and configured Azure IAM/RBAC access roles for teammates in the Azure Portal with AI guidance. |
| **Manual Live Deployments** | **Direct Personal Execution *(Shared with Backend Teammate)*** | Live deployments are manual; I contributed to running deployments alongside the other backend developer depending on who deployed. |
| **SSH Timeout Diagnostics (Case 2)** | **Direct Personal Execution** | Personally ran the layer-by-layer SSH timeout diagnostics across Azure Portal state, DNS, TCP port 22 reachability, NSG rules, and Azure Run Command. |
| **Local Redis on the VM** | **Directed / Configured Using AI Agents** | Installed and configured local Redis on the Ubuntu VM using AI agents. |
| **Nginx, Gunicorn, `systemd` & TLS Certificates** | **AI-Agent-Assisted / Executed** | AI agents wrote the Nginx and Gunicorn configurations, configured `systemd` units (web + background workers), and handled TLS certificate issuance under my direction. |
| **Linux Verification Tests (Redis, Gunicorn, Nginx)** | **AI-Agent-Executed** | AI agents ran Linux command-line test cases to verify Redis, Gunicorn, and Nginx behavior on the server. |
| **DNS Configuration** | **Teammate-Managed** | Configured by a teammate against the Azure VM's static public IP. |
| **Managed PostgreSQL & Database Operations** | **Teammate-Managed** | All PostgreSQL provisioning, incoming SSL enforcement, TLS verification probes, database migrations, and staging DB diagnostics (Case 3) were handled by the other backend developer. |

---

## 3. Infrastructure Components

### A. Cloud Virtual Machine, Static IP & Operating System
- **Platform:** Microsoft Azure Linux Virtual Machine running **Ubuntu 24.04 LTS (x64)** with 2 vCPUs, 4 GiB RAM, and a configured **Azure static public IP**.
- **Directory Separation:** Source checkout lives in a separate repository directory on the VM, while compiled frontend assets are published into a dedicated Nginx web root (represented here by the neutral placeholder `/var/www/APP_ROOT/frontend`) and ACME challenge files live under standard webroot challenge paths.

### B. SSH Access and Network Security
- **Authentication:** SSH public-key authentication only (private keys kept strictly outside version control).
- **Azure Network Security Group (NSG) *(configured directly by me)*:**
  - **HTTP & HTTPS (TCP 80 / 443):** Open to internet clients for ACME verification, HTTPS redirection, and public web traffic.
  - **SSH (TCP 22):** Restricted to explicit source IP allowlist entries rather than open to all addresses.
  - **Internal Application & Cache Ports:** Kept off the public internet and bound to private loopback interfaces only.

### C. DNS and HTTPS
- DNS was configured by a teammate against the VM's static public IP.
- HTTPS was set up in the Azure Portal with AI guidance, with TLS 1.2/1.3 certificates issued by an AI agent under my direction (using ACME HTTP-01 challenge routing).
- Nginx redirects HTTP requests to HTTPS and rejects requests for unrecognized hostnames.

### D. Nginx Reverse Proxy
Nginx configuration (`ops/deployment/nginx/icafe360.conf.template`, written by an AI agent) handles four architectural roles:
1. **TLS Termination & Security Headers:** Terminates HTTPS, applies browser security headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`), and blocks direct access to hidden dot-files (except ACME verification paths).
2. **SPA Static Serving:** Serves built Vite/Vue assets with SPA history fallback and revalidation rules on the entry HTML and release metadata (`/release.json`).
3. **API Proxying:** Forwards `/api/` and `/api/chatbot/` requests over keepalive connections to loopback Gunicorn with bounded request sizes and timeouts.
4. **Edge Rate Limiting:** Applies separate edge rate-limit and connection-bound zones for public customer traffic and protected employee authentication routes.

### E. Gunicorn and Django Production Runtime
- **Application Server:** Gunicorn (configured by an AI agent) runs synchronous WSGI workers bound to a private loopback interface behind Nginx, with periodic worker recycling and multiprocess Prometheus cleanup hooks.
- **Fail-Closed Django Production Settings (`backend/eye_dine/settings/production.py`):**
  - Disables local `.env` file loading in production so configuration must be injected through the service environment.
  - Validates required startup invariants before booting: `DEBUG=False`, strong signing and MFA encryption secrets, explicit `ALLOWED_HOSTS` (no wildcards), loopback trusted-proxy enforcement, PostgreSQL over TLS using a least-privilege runtime role (rejecting administrator roles), and TLS-enabled Redis configuration.

### F. Supporting Services, Local Redis & `systemd` Workers
Because Gunicorn handles synchronous HTTP requests, background reliability tasks are supervised as independent `systemd` units (configured by AI agents):
- **Web service:** Gunicorn serving the Django WSGI application.
- **Kitchen recovery worker (`run_kitchen_worker`):** Reconciles Redis kitchen state and retries `StaffOrderProjection` markers from PostgreSQL.
- **Staff import worker (`run_staff_import_worker`):** Processes queued CSV/XLSX bulk staff imports.
- **Settings worker (`run_settings_worker`):** Processes asynchronous store-settings side-effects.
- **Local Redis on the VM:** Installed and configured locally on the Ubuntu VM using AI agents, split across three logical databases (caches/carts, sessions/revocation, rate limits).
- **Managed PostgreSQL *(Teammate-Managed)*:** External managed cloud PostgreSQL over TLS, with schema migrations applied through a separate privileged operator connection by the backend teammate.

---

## 4. Deployment Validation Procedures

Because live releases are **manual** (shared between me and the other backend developer), each deployment is validated against the live ingress rather than relying on `git rev-parse HEAD` alone:

1. **Django Deploy Check & Static Collection:** Run Django's deployment checks and static asset collection under production settings.
2. **Release Identity Verification:** Verify that the published `/release.json` marker, SPA entry HTML assets, and `/api/health/ready/` version metadata match the intended commit SHA.
3. **Health & Readiness Endpoints:**
   - `GET /api/health/live/` — confirms WSGI process liveness.
   - `GET /api/health/ready/` — verifies database connectivity, Redis aliases, and kitchen worker readiness.
   - `GET /api/health/metrics/` — token-protected Prometheus metrics endpoint for operational monitoring.
4. **End-to-End & Service Checks:** Manual end-to-end verification across Customer, Staff, and Admin portals, supplemented by AI-agent-executed Linux checks for Redis, Gunicorn, and Nginx test cases.
5. **Controlled Database Migrations *(Teammate-Managed)*:** Schema migrations are applied once per database through a separate privileged operator connection by the backend teammate.
6. **Production Testing Boundary:** Once real-user transition began, testing in or against production was prohibited; automated test suites run only against isolated local or staging environments.

---

## 5. Real Troubleshooting Lessons Encountered

### Case 1: Stale Public Site Despite Updated Git Checkout *(AI-Agent-Executed Remediation)*
- **Symptom:** The VM's Git checkout was at the latest commit, yet the live website served older UI assets and `/api/health/ready/` reported an older release version.
- **Root Cause:** Pulling Git commits only updates source files on disk. Nginx was still serving an older Vite build from the separate published static directory (neutral placeholder: `/var/www/APP_ROOT/frontend`), and already-running Gunicorn/worker processes retained the previous release environment and outdated Python packages.
- **Resolution (AI-Agent-Executed):** An AI agent executed the Linux CLI release steps—rebuilding and publishing the Vue `dist` bundle, synchronizing Python dependencies, updating release metadata in the service environment, restarting the `systemd` web and worker units, and verifying HTML/asset parity plus `/release.json` and `/api/health/ready/` output.

### Case 2: Intermittent SSH Connection Timeout Investigation *(Personally Diagnosed)*
- **Symptom:** SSH to TCP port 22 timed out during a maintenance session.
- **Diagnostic Checklist I Ran:**
  1. Checked VM state and static public IP in the Azure Portal and verified DNS resolution (`Resolve-DnsName`).
  2. Tested raw TCP reachability on port 22 (`Test-NetConnection`).
  3. Inspected my Azure NSG inbound rules to confirm they matched the public egress IP (`/32`) rather than a private LAN address.
  4. Checked via Azure Run Command that `ssh.service` was active and listening on port 22 inside the VM, without widening port 22 to `Any`.
- **Outcome:** Connectivity returned on retest with no insecure NSG relaxation; the incident produced a repeatable layer-by-layer SSH troubleshooting checklist.

### Case 3: Staging Database DNS Sandbox Issue & TLS Verification *(Teammate-Handled)*
- **Symptom:** Backend database test commands failed DNS resolution against the staging managed PostgreSQL pooler.
- **Root Cause:** Network-restricted command sandboxing blocked outbound DNS resolution rather than the database hostname being invalid.
- **Follow-Up Hardening (Backend Teammate):** The backend teammate who managed PostgreSQL verified DNS resolution with approved network access, configured incoming SSL enforcement on the managed PostgreSQL dashboard, and ran isolated staging probe tests confirming encrypted connections, plaintext rejection, and `verify-full` certificate/hostname checks.

---

## 6. Experimental, Incomplete, or Unverified Infrastructure

The following items exist in repository files or planning docs and are **not** verified production deployments:

- **Multi-VM Primary / Failover Topology:** Repository documentation outlines a two-VM primary plus staging/failover/backup role split, but guest configuration, DNS cutover, failover automation, and backup automation have **not** been operationally verified.
- **Docker Compose Production Packaging:** Dockerfiles (`backend/Dockerfile`, `frontend/Dockerfile`) and `ops/deployment/compose.production.yml` were added late in development for containerized deployment, but have **not** been verified in live production and require further configuration validation before any production use.
- **Automated CI/CD Deployment Pipelines:** GitHub Actions workflows exist for CI and staging validation, while live deployment was performed manually over SSH rather than through automated continuous deployment.
