# M12 — Liam CRM / Telefonchy evidence checkpoint

**Checked:** 2026-12-24  
**Scope:** Slack #general recent timeline; GitHub tracker, registry, preflight and prior checkpoint; read-only WordPress plugin inventory including MU/drop-ins; public web lookup of Telefonchy API documentation and its standalone WordPress plugin listing. No plugin files, settings, CRM records, call logs, credentials or customer information accessed or changed.

## Slack and operating input
- Read the newest bounded page of #general and the next history page for context. The newest visible entries were prior Executive OS reports; no new user instruction affecting M12 was present in the reviewed window.
- No recent parent message in the inspected newest page had replies requiring thread expansion.
- The Slack and GitHub connections were active.

## WordPress evidence — 2026-12-24
Read-only inventory returned **22 plugin/drop-in entries** and **no warnings**.
- `liam/liam.php`: Liam, v0.2.0, **inactive**; description “Liam CRM Phase 1”.
- `liam-crm/liam-crm.php`: Liam CRM, v2.1.5, **active**; author metadata “Hamid Ketabforoosh”; modified metadata 2026-12-21T16:01:51Z. Its installed description claims a CRM hub with Telefonchy VoIP API Pull/Webhook, marketing leads/tasks, WooCommerce matching and Telegram alerts. Description/metadata are not proof the integrations work.
- `updraftplus/updraftplus.php`: v1.26.17, **active**. Active status does not prove a current backup or tested restore.
- No standalone Telefonchy plugin entry appeared in the 22 returned records. This does not rule out an external Telefonchy account or integration embedded in Liam CRM.

The 2026-12-18 checkpoint had incorrectly recorded legacy `liam/liam.php` as active. The 2026-12-22 and 2026-12-23 inventories, and this 2026-12-24 inventory, show it inactive while the distinct Liam CRM plugin is active. The earlier active-status claim for legacy Liam is superseded.

## Public Telefonchy documentation found — 2026-12-24
- Public repository: https://github.com/telefonchy/webservice-document — “Telefonchy API Client Documents”, MIT license. Its README documents:
  - `GET https://telefonchy.com/webservice/v1/services`, requiring a customer-panel-generated `webservice-token`; response includes service IDs, trunk/line information and extensions.
  - `GET|POST https://telefonchy.com/webservice/v1/calls`, requiring `webservice_token` and `service_id`; supports page/sort parameters and returns call records.
  - The documentation also describes CDR webhook events configured in the customer panel.
- Source detail: https://github.com/telefonchy/webservice-document (README sections “دریافت اطلاعات پایه سرویس”, “دریافت لیست تماس ها”, and “CDR”).
- A public standalone Telefonchy WordPress plugin listing was also found: https://wp-packages.org/packages/wp-plugin/telefonchy and https://plugins.wpmayor.com/plugin/telefonchy. Public metadata identifies version 1.0.5, last updated 2021-07-24, and an old compatibility declaration (tested up to WordPress 5.7.22). This package is not present in the current WordPress inventory. It is not the active Liam CRM package and must not be treated as its source.
- This public documentation clarifies API prerequisites only. It does **not** verify this user's account, token, service_id, number ownership, live connection, webhook status, or routing. No API request was made and no secrets were accessed.

## Remaining blockers
1. Trusted source/release artifact and checksum for the active `liam-crm/liam-crm.php` v2.1.5; clarify whether legacy Liam is obsolete or related.
2. Confirmed target WordPress environment and least-privilege read-only access to non-secret configuration.
3. Current backup plus tested restore path, or verified staging environment.
4. CRM field purposes, access roles, retention/deletion, audit and export controls.
5. Telefonchy account and number ownership; obtain service_id through authorized customer panel/API; verify API/webhook health, routing, business hours, consent/no-contact handling and fallback.
6. Explicit owner approval before any production install, activation, configuration change, migration or live-call test.

## Safety boundary
No plugin was installed, activated, deactivated, updated or configured. No CRM records, phone numbers, credentials or call logs were opened. No API calls, calls, SMS, callbacks, migrations or external follow-ups were initiated. No paid service or subscription was used.

## Next bounded action
Obtain a trusted v2.1.5 release artifact/provenance and verify package integrity in a safe read-only/staging context. If the artifact or environment cannot be supplied through existing authorized access, report the exact blocker and wait; do not retry via alternate routes or bypass permissions.
