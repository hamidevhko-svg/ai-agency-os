# Decision Record — 2026-12-26 — M12 Telefonchy data boundary

## Evidence
The public Telefonchy API documentation at https://github.com/telefonchy/webservice-document was rechecked on 2026-12-26. Its services endpoint requires a customer-panel webservice token and returns service identifiers, trunks/numbers, credit and extensions. Its calls endpoint requires a token plus service_id and returns call records. Documented call/CDR fields may include caller and destination numbers, contact names/company/email/address/notes, call status/type, wait/talk durations, recording file identifiers and cost values. The documentation describes customer-configured CDR webhooks.

This is documentation evidence only. It does not prove this user's account, token, service_id, number ownership, webhook setup, webhook authenticity, replay protection, live connection or routing. No authenticated API request was made.

## Decisions
- Keep M12 open; public API documentation alone does not satisfy the package, environment, account or routing gates.
- Do not place secrets, raw phone numbers, contact records, recording identifiers or raw CDR payloads in Slack or public GitHub.
- Before any integration, define an allowlisted minimal data schema, purpose, retention/deletion schedule, least-privilege roles and audit/export controls.
- Verify webhook signature/authenticity and replay/idempotency controls before accepting events. The reviewed README does not describe these protections; implementation is unknown, not presumed absent.
- No API/CDR ingestion, plugin installation/activation, configuration changes, data migration, outbound message or live-call test without explicit approval and verified staging/backup.

## Required evidence / next action
Obtain trusted source/release artifact and checksum for active Liam CRM v2.1.5, clarify the inactive legacy plugin's relationship, and confirm staging or least-privilege read-only access. Then verify backup/restore, CRM permissions/retention, Telefonchy account/number ownership, service_id, API/webhook health and routing.
