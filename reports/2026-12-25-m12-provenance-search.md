# M12 — Public provenance lookup checkpoint

**Checked:** 2026-12-25

## Operating input
- Read two bounded pages (30 parent messages total) from Slack `#general`. The newest visible entries were prior Executive OS reports; no new user instruction changing M12 was present.
- No recent parent message in the inspected newest page exposed a reply thread requiring expansion.
- Read the current GitHub milestone tracker, M12 checkpoint dated 2026-12-24, decision record, repository tree and recent commits. M12 remains the sole unfinished milestone in tracker order.

## Fresh public lookup
- Rechecked public web results for the exact active package identity `liam-crm/liam-crm.php`, version `2.1.5`, and Telefonchy's official public integration documentation.
- The public Telefonchy documentation remains available at https://github.com/telefonchy/webservice-document. It documents a services endpoint that returns `service_id` using a customer-panel-generated `webservice-token`, a calls endpoint requiring `webservice_token` and `service_id`, and CDR webhook configuration. This documents API prerequisites only; it does not prove this account's access, credentials, service, line ownership, webhook or routing.
- The fresh search did not surface a trusted public release artifact, source repository, signed release or checksum matching the active Liam CRM v2.1.5 package. This is a search result, not proof that no private/internal source exists.
- The separately listed public Telefonchy WordPress plugin v1.0.5 is not the active Liam CRM package and is not present in the last verified WordPress inventory. It is not acceptable provenance for Liam CRM.

## Result / blocker
The next M12 action requires the owner to provide the trusted source/release ZIP or repository/tag and checksum for Liam CRM v2.1.5, or expose an already-authorized source containing those exact artifacts. The target non-production or least-privilege read-only environment must also be identified before integrity inspection. No authorized artifact was available in the current connected GitHub repository.

## Safety
No WordPress access or changes in this run; no plugin files, settings, CRM records, call logs, credentials or customer information accessed. No Telefonchy API request was made. No installation, configuration, migration, calls, SMS, callback, external follow-up or spending occurred.

## Next
Wait for trusted Liam CRM v2.1.5 provenance/checksum and approved safe environment details. Do not search alternate private locations, request or expose secrets in Slack, or bypass access controls.
