# Screenshots Guide — iCafe360 Portfolio

No existing screenshots from the private repository were copied here because repository artifacts may contain partner café branding, live deployment URLs, infrastructure identifiers, or unredacted operational data.

Use this checklist to capture clean, **sanitized** screenshots from an **isolated local development environment** (never from production) before publishing this portfolio on GitHub.

---

## Mandatory Sanitization Rules (Before Saving Any Screenshot)

Before committing any image to this folder, verify that **none** of the following appear in the frame (including browser address bars, DevTools, terminal prompts, or notifications):

- Real partner café business name, phone number, street address, or proprietary menu photos without permission (use generic placeholder items or confirm permission first)
- Live production or staging URLs, cloud-assigned VM hostnames, or public/private IP addresses
- Azure Subscription IDs, Resource Group names, VM names, or NSG rule source IPs
- Supabase project URLs, project references, database connection strings, API keys, or tokens
- Personal email addresses, real customer names, or teammates' real names/handles
- Local Windows/Linux usernames or private `.pem` key paths in terminal screenshots

---

## Recommended Screenshots to Capture Manually

### 1. Customer Experience (`01-customer-*.png`)
- `01-customer-home-recommendations.png` — Main customer homepage showing the iCafe360 interface and contextual recommendation hero (light or dark mode).
- `02-customer-menu-browsing.png` — Menu browsing page with category tabs, dietary/mood/weather filters, and item customization modal.
- `03-customer-ai-concierge-corie.png` — AI café concierge (**Corie**, team-led feature) showing natural-language food recommendations and interactive menu cards.
- `04-customer-cart-and-checkout.png` — Cart drawer and checkout summary clearly showing fulfillment options and order total (with **no** in-app payment collection, reflecting the client-defined requirement documented in ADR 0004).
- `05-customer-order-tracking.png` — Customer order confirmation and live status tracker showing order progression stages.

### 2. Staff & Admin Operations (`06-staff-*.png`, `07-admin-*.png`)
- `06-staff-order-queue.png` — Staff portal (`/staff`) live order queue (board or list view) showing ticket customization snapshots and guarded status action buttons.
- `07-staff-menu-availability.png` — Staff menu availability toggle view.
- `08-admin-dashboard-and-analytics.png` — Admin portal (`/admin`) overview dashboard with synthetic/demo chart data.
- `09-admin-audit-logs.png` — Admin audit log viewer showing sanitized synthetic order/catalog change entries (blur or use dummy actors/IPs).

### 3. Architecture & Cloud Deployment (`10-infra-*.png`)
- `10-architecture-diagram-rendered.png` *(optional)* — Exported PNG/SVG render of `diagrams/system-architecture.mmd` for viewers that do not render Mermaid natively.
- `11-deployment-health-check.png` — Sanitized curl/browser output of `/api/health/ready/` from a local or sanitized mock response showing database, Redis, and worker readiness structure (with version/host details redacted).
- `12-azure-nsg-architecture-sanitized.png` *(optional)* — Heavily redacted Azure NSG inbound rules table showing only port `80`/`443` public allow and restricted port `22` rule structure (blur/crop subscription ID, resource group, VM name, and all IP addresses).

---

## Suggested Markdown Embed Pattern for `README.md`

Once screenshots are captured and verified clean, embed them in `README.md` using relative paths:

```markdown
![Customer Menu and Recommendations](screenshots/01-customer-home-recommendations.png)
![Staff Order Queue](screenshots/06-staff-order-queue.png)
```
