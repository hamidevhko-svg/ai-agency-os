# Decision Record — 2026-12-27 — M12 WordPress inventory evidence

## Evidence
An authorized read-only WordPress plugin inventory was completed on 2026-12-27 with must-use/drop-in entries included and update checks skipped. It returned 22 plugin/drop-in entries and zero warnings.

Relevant plugin metadata:
- `liam-crm/liam-crm.php`: active, v2.1.5, author metadata Hamid Ketabforoosh, modified 2026-12-21T16:01:51Z, auto-update disabled.
- `liam/liam.php`: inactive, v0.2.0.
- `updraftplus/updraftplus.php`: active, v1.26.17.
- No separate Telefonchy WordPress plugin was listed.

## Interpretation
This is direct evidence of the current WordPress plugin inventory and metadata only. It does not prove the trusted source or checksum of the active Liam CRM package, code integrity, configuration, backup/restore readiness, CRM data permissions/retention, Telefonchy account/token/service_id, number ownership, webhook authenticity/replay protection or routing. The absence of a separate Telefonchy plugin does not establish absence of an external service/account.

## Decisions
- Keep M12 open; this read-only inventory advances evidence collection but does not satisfy package-integrity or operational acceptance gates.
- Do not conflate the inactive legacy Liam plugin with the distinct active Liam CRM plugin.
- Do not install, update, activate, deactivate, configure, migrate data, make authenticated API/CDR requests, configure webhooks, initiate calls/messages or spend funds without the required evidence and explicit approval.
- Keep secrets, raw phone/contact data and CDR payloads out of Slack and public GitHub records.

## Required next evidence
Obtain a trusted Liam CRM v2.1.5 release artifact/source and checksum through an already-authorized secure route; confirm a non-production/Staging or least-privilege read-only target. Then verify backup/restore, CRM permissions and retention/deletion, and Telefonchy account/number ownership and routing.
