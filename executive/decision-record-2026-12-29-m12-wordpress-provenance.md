# Decision Record — 2026-12-29 — M12 WordPress and public provenance recheck

## Evidence
- Authorized read-only WordPress inventory returned 22 plugin/drop-in entries and zero warnings.
- Active Liam CRM identifier remains liam-crm/liam-crm.php v2.1.5; the distinct legacy liam/liam.php v0.2.0 is inactive.
- UpdraftPlus v1.26.17 is active, but plugin presence does not prove a successful backup or tested restore.
- Easy MCP AI is now listed as active v2.9.0 with no update offered. The prior 2026-12-28 inventory recorded v2.8.0 with v2.9.0 offered. Current state is confirmed; actor/time of update is not established by this run.
- WooCommerce v11.3.1 offers v11.4.1; Insert Headers and Footers v2.4.3 offers v2.4.4. No update was applied.
- Public Telefonchy GitHub organization page lists two public repositories: webservice-document and webservice-php. Exact public searches for the active Liam CRM plugin identifier/version did not identify a matching release artifact/checksum.

## Decisions
- Keep M12 open. The fresh inventory improves current-state evidence but does not satisfy package integrity or operational acceptance.
- Treat Easy MCP AI v2.9.0 as current inventory evidence only; do not infer who performed the update or its approval.
- Do not apply unrelated available updates to WooCommerce or Insert Headers and Footers in this run.
- Lack of a public matching release is not proof of invalidity; request a trusted privately distributed artifact/source and checksum through an already-authorized secure route.
- Do not treat public Telefonchy API repositories as evidence of account access, token/service_id, number ownership, webhook configuration or routing.
- Keep secrets, raw phone/contact data and CDR payloads out of Slack and public GitHub.

## Required next evidence
1. Trusted Liam CRM v2.1.5 release artifact/source and checksum.
2. Confirmed non-production/Staging or least-privilege read-only target.
3. Tested backup/restore, CRM data-purpose/role/retention/deletion controls, and Telefonchy ownership/routing/webhook authentication and replay protection before any API/CDR ingestion.

No installation, update, activation, configuration change, data migration, authenticated API request, call, SMS, publishing or spending occurred.
