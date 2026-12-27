# M12 — Liam CRM / Telefonchy evidence checkpoint

**Checked:** 2026-12-26  
**Scope:** Slack #general recent bounded history (two newest pages, 30 parent messages); GitHub milestone tracker, decision log and 2026-12-24 checkpoint; fresh public web search and public Telefonchy API documentation. No WordPress admin, plugin files, CRM records, credentials, call logs or customer data were accessed in this run.

## Slack operating input
- Read the two newest bounded pages of #general (30 parent messages).
- The visible messages were prior Executive OS reports; no new user instruction or commitment changing M12 was found.
- No parent message in the reviewed window had replies requiring thread expansion.
- Slack and GitHub connections were active.

## Current tracker position
M1–M11 are marked complete in the repository tracker. M12 is the sole unfinished milestone and remains open. This run advanced only M12; no other milestone was started.

## Public Telefonchy documentation — rechecked 2026-12-26
Source: https://github.com/telefonchy/webservice-document (public repository; README documentation).

Documented interface:
- `GET /webservice/v1/services` requires a customer-panel-generated `webservice-token`; the response includes service IDs, active trunks/numbers, credit information and extensions.
- `GET|POST /webservice/v1/calls` requires `webservice_token` and `service_id`; supports pagination/sort and returns call records.
- Call records/CDR may include caller/callee numbers, contact details (including name, company, email, address and notes), call type/status, wait/talk times, recording file identifier and call cost fields.
- CDR webhook events are sent to an endpoint configured by the customer in the service panel.

The public documentation establishes API prerequisites and a potential integration surface only. It does not establish this user's account ownership, token, service_id, active connection, number ownership, webhook configuration, delivery authenticity, replay protection or call routing. No API request was made and no credentials were requested or handled.

## Data-protection decision
Because documented call/API payloads can contain personal/contact and call metadata:
1. Do not copy raw CDR payloads, caller numbers, contact fields, recording identifiers or credentials into Slack or public GitHub records.
2. Before integration, define a minimal field allowlist for the business purpose; prefer aggregate status/counts over identifiable records.
3. Confirm least-privilege access, retention/deletion, audit/export controls and a secure secret store.
4. Verify webhook authenticity and replay/idempotency controls; the reviewed public README does not specify these protections, so their implementation remains unknown.
5. Do not enable ingestion, callbacks, outbound messages or live calls without explicit owner approval and verified staging/backup.

## Remaining blockers
1. Trusted source/release artifact and checksum for active `liam-crm/liam-crm.php` v2.1.5; clarify relation to inactive legacy `liam/liam.php` v0.2.0.
2. Confirm target WordPress staging or least-privilege read-only access.
3. Current backup plus tested restore path, or verified staging clone.
4. CRM field purposes, roles, retention/deletion and audit/export controls.
5. Telefonchy account and number ownership; authorized service_id; API/webhook health and routing.
6. Owner approval before any production installation, activation, configuration change, migration or live-call test.

## Actions this run
- Rechecked the public API docs and recorded data-minimization/security requirements.
- Updated the M12 tracker and added this evidence checkpoint plus a dated decision record.
- No WordPress change, plugin installation/activation, CRM record access, API call, webhook configuration, call, SMS, external follow-up or spend occurred.

## Owner action required
Provide (through an already authorized secure route, not Slack) the trusted Liam CRM v2.1.5 artifact/source and checksum, and confirm a staging or read-only target. Do not post tokens or secrets in Slack.
