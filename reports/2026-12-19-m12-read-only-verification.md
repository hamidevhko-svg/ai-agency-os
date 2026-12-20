# M12 — Read-only WordPress inventory recheck

**Checked:** 2026-12-19 (automation run)  
**Scope:** Read-only installed plugin inventory including must-use/drop-in entries. No site settings, plugin states, files, CRM records, or call data were changed or accessed.

## Verified evidence

- WordPress returned **21 plugin/drop-in entries** with **no warnings** in this check.
- Liam CRM: identifier `liam/liam.php`, name Liam, version **0.2.0**, status **active**; modified metadata `2026-06-03T02:10:47Z`.
- UpdraftPlus: identifier `updraftplus/updraftplus.php`, version **1.26.17**, status **active**. This confirms the backup plugin is installed and active only; it does not prove a current backup exists or that restore works.
- No Telefonchy-named plugin appeared in the returned inventory. This does not establish whether an external Telefonchy account/service exists.
- The latest inventory count (21) differs from the 22 entries recorded on 2026-12-18. Treat this as a snapshot difference; no cause is inferred and no plugin state was changed.

## Interpretation

Liam's presence and active status are reconfirmed. Operational readiness remains **unverified**: package provenance/checksum, CRM configuration and permissions, retention/deletion controls, verified backup/restore or staging, Telefonchy account/number ownership, routing, consent and fallback are still outstanding.

## Safety boundary

No plugin was installed, activated, deactivated, updated or configured. No CRM records were opened. No calls, SMS, callbacks, migrations, paid services or external follow-ups were initiated.

## Evidence required to proceed

1. Trusted Liam package/source, version provenance and integrity evidence.
2. Confirmed target WordPress environment and least-privilege read-only access to relevant configuration.
3. Evidence of a current backup and tested restore path, or verified staging.
4. CRM field purpose, access roles, retention/deletion and audit controls.
5. Telefonchy account and number ownership, routing, business hours, consent/no-contact handling and failure fallback.
6. Explicit owner approval before any production installation, activation, configuration change, migration or live-call test.

**Next:** Continue M12 only after the package/environment and safety evidence above are supplied. No production changes without explicit approval.
