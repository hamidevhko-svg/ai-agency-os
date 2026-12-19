# M12 — Read-only WordPress plugin inventory checkpoint

**Checked:** 2026-12-18  
**Scope:** Read-only installed-plugin inventory including must-use/drop-in entries, plus the site's disabled-tool catalogue query for telephony/phone/call-routing. No site settings, plugin states, files, CRM records or call data were changed or accessed.

## Verified evidence

- WordPress returned **22 plugin/drop-in entries** and **no warnings**.
- **Liam CRM:** identifier liam/liam.php; name Liam; version 0.2.0; status **active**; last-modified metadata 2026-06-03T02:10:47Z.
- **UpdraftPlus:** identifier updraftplus/updraftplus.php; version 1.26.17; status **active**. This proves the backup plugin is installed and active only; it does **not** prove that a current backup exists, that it is restorable, or that a restore has been tested.
- **Telefonchy:** no matching plugin entry appeared in the 22 returned WordPress plugin/drop-in records. The site's disabled-tools query for telephony phone calls call routing returned zero matching disabled items. Neither result proves that an external Telefonchy account/service does not exist or that the current connector lacks every possible provider integration.
- No plugin ZIP, package provenance, checksum, vendor/source documentation, CRM configuration, role/permission map, retention policy, staging environment or tested restore evidence was supplied by these read-only results.

## Interpretation

The active Liam plugin's presence is reconfirmed. Operational readiness is **not** established. The plugin inventory does not expose CRM configuration or data permissions, and the active backup plugin is not evidence of a verified backup. Telefonchy account/number ownership and call routing remain unknown.

## Safety boundary

No plugin was installed, activated, deactivated, updated or configured. No CRM records were opened. No calls, SMS, callbacks, migrations or external follow-ups were initiated. No paid service or subscription was used.

## Required evidence to proceed

1. Trusted Liam package/source and version/provenance documentation; checksum or equivalent integrity evidence.
2. Confirmed target WordPress environment and least-privilege read-only access to relevant configuration.
3. Evidence of a current backup and tested restore path, or a verified staging environment.
4. CRM data-field purpose, access roles, retention/deletion and audit controls.
5. Telefonchy account and number ownership, routing, business hours, consent/no-contact handling and failure fallback.
6. Explicit owner approval before any production installation, activation, configuration change, migration or live-call test.
