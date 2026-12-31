# Deployment and Infrastructure Overview — iCafe360

This document summarizes the **verified single-VM Linux cloud deployment architecture** used for iCafe360, along with the validation and troubleshooting lessons learned during deployment.

> **Scope & Sanitization Notice:**
> - All public/private IP addresses, domain names, cloud subscription IDs, exact server regions, resource names, usernames, SSH keys, and credentials have been omitted. Filesystem paths such as `/var/www/APP_ROOT/frontend` are neutral placeholders rather than actual production paths.
> - **No application code, server configuration templates, unit files, or deployment scripts were manually written by me.** This document separates four distinct categories: **(1) verified single-VM deployed architecture**, **(2) the four Azure Portal operations I personally performed with AI guidance**, **(3) AI-agent-generated configuration artifacts and AI-agent-executed Linux/database operations**, and **(4) unverified or experimental infrastructure** (multi-VM failover and Docker Compose).

---

## 1. Verified Deployment Topology

iCafe360 was deployed on a **single Ubuntu 24.04 LTS (x64) virtual machine on Microsoft Azure** (`2 vCPU / 4 GiB RAM`), paired with an external managed PostgreSQL database over TLS and Redis for runtime state.

```mermaid
flowchart TB
    Internet["Internet Clients (HTTPS :443 / HTTP :80)"] --> NSG["Azure Network Security Group\nAllow TCP 80/443 (Public)\nAllow TCP 22 (Restricted Source Allowlist)\nBlock Internal App & Cache Ports Publicly"]
    AdminPC["Operator Workstation (SSH Key Auth)"] -->|"TCP 22 (Restricted)"| NSG

    subgraph VM["Single Azure Linux VM (Ubuntu 24.04 LTS)"]
        Nginx["Nginx\nTLS 1.2/1.3, HTTP to HTTPS Redirect,\nSecurity Headers & Rate Zones"]
        Nginx -->|"/"| Dist["Published Vue SPA Static Files\n(/var/www/APP_ROOT/frontend - placeholder)"]
        Nginx -->|"/api/* & /chatbot/*"| Gunicorn["Gunicorn WSGI (systemd)\nLoopback Interface (sync workers)"]
        Gunicorn --> Django["Django Production Settings\n(DEBUG=False, Fail-Closed)"]
        Kitchen["systemd: kitchen worker\n(run_kitchen_worker)"]
        Imports["systemd: import worker\n(run_staff_import_worker)"]
        SettingsW["systemd: settings worker\n(run_settings_worker)"]
        Redis["Redis Service\n(Loopback / TLS, DB 0/1/2)"]
    end

    NSG --> Nginx

    Django & Kitchen & Imports & SettingsW --> Redis
    Django & Kitchen & Imports & SettingsW -->|"PostgreSQL over TLS"| PG[("Managed Cloud PostgreSQL\n(Least-Privilege App Role)")]
```

*(Editable source: [diagrams/deployment-architecture.mmd](diagrams/deployment-architecture.mmd))*

---

## 2. Responsibility and Execution Breakdown

The table below distinguishes the Azure Portal operations I personally performed (with AI guidance) from configurations and commands executed by AI agents:

| Deployment Area | Classification | Execution Details |
| --- | --- | --- |
| **Azure VM Provisioning** | **Direct Configuration and Operations** | Personally provisioned the initial Ubuntu Linux virtual machine via the Azure Portal (with AI guidance) |
| **DNS-Related Settings** | **Direct Configuration and Operations** | Personally configured DNS-related settings in the Azure Portal (with AI guidance) |
| **DNS & HTTPS Setup** | **Direct Configuration and Operations** | Personally set up DNS and HTTPS (with AI guidance) |
| **Teammate Access & IAM** | **Direct Configuration and Operations** | Personally configured Azure IAM and access roles for capstone teammates (with AI guidance) |
| **Nginx, Gunicorn, `systemd`, Docker & Deployment Config Files** | **AI-Assisted Implementation** | AI coding agents generated Nginx templates, Gunicorn configs, `systemd` unit definitions, deployment scripts, and experimental Dockerfiles/Compose manifests under my direction |
| **Linux CLI Deployment, Service Setup & Release Execution** | **AI-Agent-Executed Operations** | AI agents executed Linux commands, applied server configurations, ran deployment scripts, and restarted services on the VM after I instructed or authorized them |
| **Network Security Group (NSG) & SSH Diagnostics** | **AI-Assisted / Project-Level Configuration & AI-Agent-Executed Operations** | Project NSG rules restricted SSH to explicit source IPs; SSH, NSG, and connectivity troubleshooting checks were performed with AI assistance or by AI agents rather than claimed as personal network administration |
| **PostgreSQL SSL Enforcement & TLS Verification** | **AI-Agent-Executed Operations** | Instructed the AI agent to handle incoming SSL enforcement and TLS checks; the AI agent configured the managed PostgreSQL dashboard setting and ran the isolated TLS verification probes |

---

## 3. Infrastructure Components

### A. Cloud Virtual Machine & Operating System
- **Platform:** Microsoft Azure Linux Virtual Machine running **Ubuntu 24.04 LTS (x64)** with 2 vCPUs and 4 GiB RAM.
- **Directory Separation:** Source checkout lived in a separate repository directory on the VM, while compiled frontend assets were published into a dedicated Nginx web root (represented here by the neutral placeholder `/var/www/APP_ROOT/frontend`) and ACME challenge files lived under standard webroot challenge paths.

### B. SSH Access and Network Security
- **Authentication:** SSH public-key authentication only (private keys kept strictly off the repository and outside version control).
- **Network Security Group (NSG):**
  - **HTTP & HTTPS (TCP 80 / 443):** Open to internet clients for ACME verification, HTTPS redirection, and public web traffic.
  - **SSH (TCP 22):** Restricted to explicit source IP allowlist entries rather than open to all addresses.
  - **Internal Application & Cache Ports:** Kept off the public internet and bound to private loopback interfaces only.

### C. DNS and HTTPS
- An Azure-managed DNS hostname was configured for the VM public IP, with HTTPS enabled using TLS 1.2/1.3 certificates (ACME HTTP-01 challenge routing generated in Nginx configuration as part of the AI-assisted setup).
- Nginx redirects HTTP requests to HTTPS and rejects requests for unrecognized hostnames.

### D. Nginx Reverse Proxy
Nginx performs four architectural roles in the deployment template (`ops/deployment/nginx/icafe360.conf.template`):
1. **TLS Termination & Security Headers:** Terminates HTTPS, applies standard browser security headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`), and blocks direct access to hidden dot-files (except ACME verification paths).
2. **SPA Static Serving:** Serves built Vite/Vue assets with SPA history fallback and revalidation rules on the entry HTML and release metadata (`/release.json`).
3. **API Proxying:** Forwards `/api/` and `/chatbot/` requests over keepalive connections to loopback Gunicorn with bounded request sizes and timeouts.
4. **Edge Rate Limiting:** Applies separate edge rate-limit and connection-bound zones for public customer traffic and protected employee authentication routes.

### E. Gunicorn and Django Production Runtime
- **Application Server:** Gunicorn runs synchronous WSGI workers bound to a private loopback interface behind Nginx, with periodic worker recycling and multiprocess Prometheus cleanup hooks.
- **Fail-Closed Django Production Settings (`backend/eye_dine/settings/production.py`):**
  - Disables local `.env` file loading in production so configuration must be injected through the service environment.
  - Validates required startup invariants before booting: `DEBUG=False`, strong signing and MFA encryption secrets, explicit `ALLOWED_HOSTS` (no wildcards), loopback trusted-proxy enforcement, PostgreSQL over TLS using a least-privilege runtime role (rejecting administrator roles), and TLS-enabled Redis.

### F. Supporting Services and `systemd` Workers
Because Gunicorn handles synchronous HTTP requests, background reliability tasks are supervised as independent `systemd` services:
- **Web service:** Gunicorn serving the Django WSGI application.
- **Kitchen recovery worker (`run_kitchen_worker`):** Reconciles Redis kitchen state and retries `StaffOrderProjection` markers from PostgreSQL.
- **Staff import worker (`run_staff_import_worker`):** Processes queued CSV/XLSX bulk staff imports.
- **Settings worker (`run_settings_worker`):** Processes asynchronous store-settings side-effects.
- **Database & Cache:** Managed cloud PostgreSQL (TLS enforced, separate operator connection for schema migrations) and Redis across three logical databases (caches/carts, sessions/revocation, rate limits).

---

## 4. Deployment Validation Procedures

A deployment is validated against the live ingress rather than relying on `git rev-parse HEAD` alone:

1. **Django Deploy Check & Static Collection:** Run Django's deployment checks and static asset collection under production settings.
2. **Release Identity Verification:** Verify that the published `/release.json` marker, SPA entry HTML assets, and `/api/health/ready/` version metadata match the intended commit SHA.
3. **Health & Readiness Endpoints:**
   - `GET /api/health/live/` — confirms WSGI process liveness.
   - `GET /api/health/ready/` — verifies database connectivity, Redis aliases, and kitchen worker readiness.
   - `GET /api/health/metrics/` — token-protected Prometheus metrics endpoint for operational monitoring.
4. **Controlled Database Migrations:** Apply schema migrations once per database through a separate privileged operator connection rather than the application runtime role.
5. **Production Testing Boundary:** Once real-user transition began, testing in or against production was strictly prohibited; automated test suites run only against isolated local or staging databases.

---

## 5. Real Troubleshooting Lessons Encountered

### Case 1: Stale Public Site Despite Updated Git Checkout *(AI-Agent-Executed Remediation)*
- **Symptom:** The VM's Git checkout was at the latest commit, yet the live website served older UI assets and `/api/health/ready/` reported an older release version.
- **Root Cause:** Pulling Git commits only updates source files on disk. Nginx was still serving an older Vite build from the separate published static directory (neutral placeholder: `/var/www/APP_ROOT/frontend`), and already-running Gunicorn/worker processes retained the previous release environment and outdated Python packages.
- **Resolution (AI-Agent-Executed):** After instructing the AI agent to resolve the stale deployment, the agent executed the Linux CLI release steps—rebuilding and publishing the Vue `dist` bundle, synchronizing Python dependencies, updating release metadata in the service environment, restarting the `systemd` web and worker units, and verifying HTML/asset parity plus `/release.json` and `/api/health/ready/` output.

### Case 2: Intermittent SSH Connection Timeout Investigation *(AI-Assisted / AI-Agent-Executed Diagnostics)*
- **Symptom:** SSH to TCP port 22 timed out during a maintenance session.
- **Diagnostic Checklist Applied (AI-Assisted / Project-Level):**
  1. Checked VM state and public IP in Azure Portal and DNS resolution (`Resolve-DnsName`).
  2. Tested raw TCP reachability on port 22 (`Test-NetConnection`).
  3. Inspected project Azure NSG inbound rules to confirm they matched the public egress IP (`/32`) rather than a private LAN address.
  4. Checked via Azure Run Command that `ssh.service` was active and listening on port 22 inside the VM, without widening port 22 to `Any`.
- **Outcome:** Connectivity returned on retest with no insecure NSG relaxation; the incident produced a repeatable layer-by-layer SSH troubleshooting checklist. *(These diagnostics and NSG checks are recorded as AI-assisted / project-level operations rather than personal network administration.)*

### Case 3: Database TLS Enforcement & Sandbox DNS Diagnostics *(AI-Agent-Executed)*
- **Symptom:** Backend database test commands failed DNS resolution against the staging managed PostgreSQL pooler.
- **Root Cause:** Network-restricted command sandboxing blocked outbound DNS resolution rather than the database hostname being invalid.
- **Follow-Up Hardening (Executed by AI Agent):** After I instructed the AI agent to handle database SSL enforcement and TLS verification, the AI agent verified DNS resolution with approved network access, configured incoming SSL enforcement on the managed PostgreSQL dashboard, and executed isolated staging probe tests confirming encrypted connections, plaintext rejection, and `verify-full` certificate/hostname checks. *(Recorded as an AI-Agent-Executed Operation rather than personal database administration.)*

---

## 6. Experimental, Incomplete, or Unverified Infrastructure

The following items exist in repository files or planning docs and are **not** verified production deployments:

- **Multi-VM Primary / Failover Topology:** Repository documentation outlines a two-VM primary plus staging/failover/backup role split, but guest configuration, DNS cutover, failover automation, and backup automation have **not** been operationally verified.
- **Docker Compose Production Packaging:** Dockerfiles (`backend/Dockerfile`, `frontend/Dockerfile`) and `ops/deployment/compose.production.yml` were added late in development for containerized deployment, but have **not** been verified in live production and require further configuration validation before any production use.
- **Automated CI/CD Deployment Pipelines:** GitHub Actions workflows exist for CI and staging validation, while live deployment was executed through controlled SSH release steps rather than automated continuous deployment.
