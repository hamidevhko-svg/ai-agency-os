# M12 — Liam CRM / Telefonchy evidence checkpoint

**Checked:** 2026-12-29  
**Scope:** Bounded read-only review of recent Slack #general parent messages, current GitHub tracker/M12 records, current public Telefonchy GitHub organization/API documentation, and authorized WordPress plugin inventory. No CRM records, plugin source files, credentials, call logs, webhook payloads, or customer data were accessed.

## Operating input
- Read 30 recent Slack #general parent messages across two pages. The returned messages were prior Executive OS reports; no user-originated update, new commitment, or changed instruction was present in this window.
- No parent message in the reviewed window exposed a thread/reply count or thread timestamp requiring expansion.
- Slack, GitHub and the custom WordPress read-only connection were active.

## Tracker position
- M1–M11 are marked complete in the current repository tracker.
- M12 remains the sole unfinished milestone.
- This run advanced M12 only; no other milestone was started.

## New WordPress evidence — 2026-12-29
Authorized read-only plugin inventory:
- Parameters: include_mu_dropins=true; skip_update_check=true.
- Result: **22 plugin/drop-in entries; zero warnings.**
- liam-crm/liam-crm.php: active, version 2.1.5, author metadata Hamid Ketabforroosh, main-file modified 2026-12-21T16:01:51Z, auto-update disabled, no update offered.
- liam/liam.php: inactive, version 0.2.0; distinct legacy plugin identifier.
- updraftplus/updraftplus.php: active, version 1.26.17; inventory does not prove a successful backup or tested restore.
- easy-mcp-ai/easy-mcp-ai.php: active, version 2.9.0, no update offered. The 2026-12-28 inventory recorded 2.8.0 with 2.9.0 available; this run confirms the current version only and does not establish who or when applied the update.
- woocommerce/woocommerce.php: active, version 11.3.1; update 11.4.1 available.
- insert-headers-and-footers/ihaf.php: active, version 2.4.3; update 2.4.4 available.
- No plugin update was applied during this run.
- No separate Telefonchy WordPress plugin appeared in the inventory.

This inventory verifies plugin-list metadata only. It does not verify the installed ZIP/source provenance, checksum, code integrity, configuration, backup/restore, CRM permissions/retention, Telefonchy account/token/service_id, number ownership, webhook security or call routing.

## Public source check — 2026-12-29
- Current public GitHub organization page for Telefonchy identifies the organization as Cloud-PBX infrastructure and lists two public repositories: **webservice-document** (API client documents) and **webservice-php** (PHP API client).
- Exact public searches for liam-crm/liam-crm.php v2.1.5 and Liam CRM / Hamid Ketabforroosh did not return a corroborating release artifact or checksum.
- This is absence of public corroboration, not proof that the plugin is invalid; it may be privately distributed.
- Public Telefonchy documentation does not prove access to this owner's account, token availability, service_id, number ownership, webhook configuration or routing.

## Evidence-backed change
- Updated the current plugin inventory facts and corrected the Easy MCP AI version delta against the 2026-12-28 baseline.
- Recorded two currently available, unrelated plugin updates without applying them.
- Recorded the current public Telefonchy repository footprint and the unsuccessful exact public provenance search.
- Updated the central M12 tracker only; M12 remains open.

## Owner action required
Provide through an already-authorized secure route:
1. Trusted Liam CRM v2.1.5 release artifact/source and checksum.
2. Confirmation of the intended non-production/Staging or least-privilege read-only target.
3. Later gates still require tested backup/restore, CRM data-purpose/roles/retention/deletion controls, and evidence of Telefonchy account/number ownership, webhook authentication/replay protection and routing.

Do not send tokens, passwords, raw phone numbers, contact records or CDR payloads in Slack.

## Safety boundary
No plugin install/update/activation/deactivation, WordPress configuration/file write, CRM record access, authenticated Telefonchy API request, webhook setup, data migration, call, SMS, external follow-up, publishing or spending occurred.
