# M12 — WordPress plugin inventory checkpoint

**Checked:** 2026-12-22 (current read-only inventory)  
**Scope:** Installed WordPress plugin inventory including must-use/drop-in entries. Update checks were skipped; no outbound check to wordpress.org. No site settings, plugin states, files, CRM records or call data were changed or accessed.

## Verified evidence

- WordPress returned **22 plugin/drop-in entries** and **no warnings**.
- **Legacy Liam entry:** identifier `liam/liam.php`; name Liam; version 0.2.0; status **inactive**; recently_active true; modified metadata 2026-06-03T02:10:47Z.
- **Distinct Liam CRM entry:** identifier `liam-crm/liam-crm.php`; name Liam CRM; version 2.1.5; status **active**; description identifies it as a unified WordPress CRM hub for Telefonchy VoIP calls (API Pull + Webhook), marketing tasks/leads, WooCommerce order matching and Telegram alerts, with no clinical note storage; modified metadata 2026-12-21T16:01:51Z.
- **UpdraftPlus:** identifier `updraftplus/updraftplus.php`; version 1.26.17; status **active**. This proves the backup plugin is installed and active only; it does **not** prove that a current backup exists, that it is restorable, or that a restore has been tested.
- **Telefonchy:** no matching plugin entry appeared in the 22 returned WordPress plugin/drop-in records. This does not establish whether an external Telefonchy account/service exists or whether the active Liam CRM has a working external connection.
- Inventory query returned no warnings. Update checks were skipped, so this is not a current vulnerability/update assessment.
- No package ZIP, trusted source/provenance, checksum, vendor documentation, CRM configuration, role/permission map, retention policy, staging environment or tested restore evidence was supplied by this inventory.

## Reconciliation against prior checkpoint

The 2026-12-18 checkpoint recorded `liam/liam.php` v0.2.0 as active. The 2026-12-22 inventory instead shows that legacy entry as inactive and a **different plugin identity**, `liam-crm/liam-crm.php` v2.1.5, as active. The earlier claim that Liam v0.2.0 remains active is therefore superseded. The relationship between the legacy plugin and the newer plugin is not inferred.

## Interpretation

A Liam CRM plugin is present and active at v2.1.5, but operational readiness is **not** established. Plugin inventory does not expose configuration correctness, CRM permissions, API/webhook health, data retention controls or telephony routing. Active UpdraftPlus does not establish a verified backup. Telefonchy account/number ownership and call routing remain unknown.

## Safety boundary

No plugin was installed, activated, deactivated, updated or configured. No CRM records were opened. No calls, SMS, callbacks, migrations or external follow-ups were initiated. No paid service or subscription was used.

## Required evidence to proceed

1. Trusted source/release artifact for the active `liam-crm/liam-crm.php` v2.1.5 package, with provenance/integrity evidence; clarify whether the legacy `liam/liam.php` is related or obsolete.
2. Confirmed target WordPress environment and least-privilege read-only access to relevant configuration.
3. Evidence of a current backup and tested restore path, or a verified staging environment.
4. CRM data-field purpose, access roles, retention/deletion and audit controls.
5. Evidence of Telefonchy account and number ownership, API/webhook connection status, routing, business hours, consent/no-contact handling and failure fallback.
6. Explicit owner approval before any production installation, activation, configuration change, migration or live-call test.
