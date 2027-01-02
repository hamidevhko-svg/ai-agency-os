# Decision Record — 2027-01-01 — M12 provenance and CDR data boundary

## Evidence
- Slack: 30 newest #general parent messages reviewed across two pages. They were prior Executive OS reports. Targeted search for owner-authored messages after 2026-12-30 returned two prior reports only. No new owner approval or instruction was found. No replies were indicated in the reviewed parent window.
- GitHub: current main tracker marks M1–M11 complete and M12 as the only unfinished milestone. Read the 2026-12-31 checkpoint and 2026-12-30 decision record before this update.
- Public Telefonchy API documentation describes service and call endpoints. The call/CDR schema can contain source/destination numbers, contact details, call identifiers, recording file IDs, timestamps, status and costs.
- WordPress.org Plugin Developer FAQ, updated 2026-11-10, notes that plugins may be privately released, including via GitHub. Lack of a public directory entry or public artifact is not proof of invalidity.
- No public exact-name Liam CRM v2.1.5 release artifact/checksum was found. This is not proof of invalidity.
- Last authorized WordPress inventory remains the 2026-12-30 snapshot; no new WordPress inventory was performed in this run.

## Decisions
- Keep M12 open and blocked at Package Integrity Verification pending a trusted Liam CRM v2.1.5 release artifact/source and checksum plus confirmation of a non-production or least-privilege read-only target.
- Treat the API documentation as a description of possible service capability, not evidence of account access, token/service_id, number ownership, webhook configuration or routing.
- Treat caller/callee numbers, contact details, recording identifiers and call costs in calls/CDR payloads as sensitive operational data. Do not ingest until a minimal field map, purpose, retention/deletion policy, access controls and webhook authentication/replay protections are approved.
- Do not infer invalidity from lack of public corroboration; the package may be privately distributed.
- Preserve Yektanet campaign NO-GO / PAUSED. The stage-17 draft/measurement summary is not activation or spend approval.

## Required next evidence
1. Trusted Liam CRM v2.1.5 release artifact/source and matching checksum.
2. Confirmed non-production/Staging or least-privilege read-only target.
3. Tested backup/restore evidence.
4. CRM role/purpose/retention/deletion controls.
5. Telefonchy account/token/service_id availability, number ownership, webhook authentication/replay protection and routing evidence.

No installation, update, activation, configuration change, data migration, authenticated API request, CRM record access, call, SMS, campaign publication or spending occurred.
