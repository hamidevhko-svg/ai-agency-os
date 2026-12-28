# M12 — Liam CRM / Telefonchy evidence checkpoint

**Checked:** 2026-12-27  
**Scope:** Bounded read-only review of Slack #general, GitHub tracker/records, public Telefonchy documentation search, and authorized WordPress plugin inventory. No CRM records, plugin source files, credentials, call logs, webhook payloads or customer data were accessed.

## Operating input
- Read the two newest bounded pages of Slack #general (30 parent messages).
- The reviewed messages were prior Executive OS reports; no new user-originated instruction or commitment changing M12 was found.
- No parent message in the reviewed window showed replies requiring thread expansion.
- Slack and GitHub connections were active. An authorized WordPress read-only plugin inventory action was also available.

## Tracker position
M1–M11 are checked complete in the current repository tracker. M12 is the sole unfinished milestone. This run advanced only M12; no other milestone was started.

## New WordPress evidence — 2026-12-27
Read-only WordPress plugin inventory was executed with:
- `include_mu_dropins=true`
- `skip_update_check=true`
- Result: **22 plugin/drop-in entries; 0 warnings**.

Relevant returned metadata:
| Plugin identifier | Status | Version | Additional evidence |
|---|---|---:|---|
| `liam-crm/liam-crm.php` | active | 2.1.5 | Author metadata: Hamid Ketabforoosh; modified 2026-12-21T16:01:51Z; auto-update disabled |
| `liam/liam.php` | inactive | 0.2.0 | Distinct legacy plugin identifier |
| `updraftplus/updraftplus.php` | active | 1.26.17 | Active plugin only; no backup/restore evidence returned |

No separate Telefonchy WordPress plugin appeared in this inventory. That does not prove absence of an external Telefonchy account/service.

The result verifies only the WordPress plugin list and metadata. It does not verify package provenance, release checksum, code integrity, installed configuration, backup/restore, CRM permissions/retention, Telefonchy credentials/service_id, number ownership, webhook security or routing.

## Public information recheck
The public Telefonchy API documentation remains available at https://github.com/telefonchy/webservice-document. It documents a services endpoint requiring a customer-panel webservice token and a calls endpoint requiring token plus service_id; call/CDR fields can include personal/contact details and call metadata. This documentation is not evidence of this user's account access or connection.

A fresh public web search for a trusted release repository/artifact/checksum matching the active Liam CRM v2.1.5 did not identify a corroborating public source. This is lack of public corroboration, not proof that the plugin is invalid; it may be privately distributed.

## Evidence-backed change
- Added a current read-only WordPress inventory observation to the M12 preflight.
- Recorded the distinct active and inactive Liam plugin identifiers to prevent conflating the legacy plugin with Liam CRM.
- Updated the central milestone tracker only for M12.

## Owner action required
Provide through an already-authorized secure route:
1. Trusted Liam CRM v2.1.5 release artifact/source and checksum.
2. Confirmation of the intended non-production/Staging or least-privilege read-only target.
3. Later gates still require tested backup/restore, CRM data-purpose/role/retention/deletion controls, and evidence of Telefonchy account/number ownership and routing.

Do not send tokens, passwords, raw phone numbers, contact records or CDR payloads in Slack.

## Safety boundary
No plugin installation/update/activation/deactivation, configuration change, file write on WordPress, CRM record access, authenticated Telefonchy API request, webhook setup, migration, call, SMS, external follow-up, publishing or spending occurred.

## Next step
Continue M12 only: obtain trusted package provenance/checksum and confirm the non-production/read-only target; then inspect package integrity and proceed through the remaining M12 acceptance gates.
