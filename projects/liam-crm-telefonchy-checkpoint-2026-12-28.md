# M12 — Liam CRM / Telefonchy evidence checkpoint

**Checked:** 2026-12-28  
**Scope:** Bounded read-only review of the latest 30 Slack #general parent messages, current GitHub tracker and M12 records, current public Telefonchy API documentation, and authorized WordPress plugin inventory. No CRM records, plugin source files, credentials, call logs, webhook payloads, or customer data were accessed.

## Operating input
- Read the two newest bounded pages of Slack #general (30 parent messages).
- All 30 returned messages were prior Executive OS reports from the automation account; no user-originated update, new commitment, or changed instruction was present.
- No parent message in the reviewed window had a thread/reply count or thread timestamp requiring expansion.
- Slack, GitHub and the custom WordPress read-only connection were active.

## Tracker position
M1–M11 are marked complete in the current repository tracker. M12 is the sole unfinished milestone. This run advanced M12 only; no other milestone was started.

## New WordPress evidence — 2026-12-28
Read-only WordPress plugin inventory was executed with:
- `include_mu_dropins=true`
- `skip_update_check=true`
- Result: **22 plugin/drop-in entries; 0 warnings**.

Relevant returned metadata:
| Plugin identifier | Status | Installed version | New version offered | Additional evidence |
|---|---|---:|---:|---|
| `liam-crm/liam-crm.php` | active | 2.1.5 | none | Author metadata: Hamid Ketabforoosh; modified 2026-12-21T16:01:51Z; auto-update disabled |
| `liam/liam.php` | inactive | 0.2.0 | none | Distinct legacy plugin identifier |
| `updraftplus/updraftplus.php` | active | 1.26.17 | none | Active plugin only; no backup/restore evidence returned |
| `easy-mcp-ai/easy-mcp-ai.php` | active | 2.8.0 | 2.9.0 | Update available; not installed |
| `woocommerce/woocommerce.php` | active | 11.3.1 | 11.4.1 | Update available; not installed |

The inventory reported no update for Liam CRM. Two unrelated plugin updates are available. They were not applied: this run was read-only and no update approval was provided. Their presence is recorded as environment maintenance information, not as a reason to change production.

No separate Telefonchy WordPress plugin appeared in this inventory. That does not prove absence of an external Telefonchy account/service.

The result verifies only the WordPress plugin list and returned metadata. It does not verify package provenance, release checksum, code integrity, installed configuration, backup/restore, CRM permissions/retention, Telefonchy credentials/service_id, number ownership, webhook security or routing.

## Public information recheck
The public Telefonchy API documentation remains available at https://github.com/telefonchy/webservice-document. It documents a services endpoint requiring a customer-panel webservice token and a calls endpoint requiring token plus service_id; call/CDR fields can include personal/contact details and call metadata. This documentation is not evidence of this user's account access or connection.

A fresh public web search for a trusted release repository/artifact/checksum matching the active Liam CRM v2.1.5 did not identify a corroborating public source. This is lack of public corroboration, not proof that the plugin is invalid; it may be privately distributed.

## Evidence-backed change
- Re-ran the authorized WordPress plugin inventory read-only and confirmed 22 entries with zero warnings.
- Recorded two available updates (Easy MCP AI 2.8.0 → 2.9.0; WooCommerce 11.3.1 → 11.4.1) without applying either.
- Reconfirmed the distinct active and inactive Liam plugin identifiers.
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
