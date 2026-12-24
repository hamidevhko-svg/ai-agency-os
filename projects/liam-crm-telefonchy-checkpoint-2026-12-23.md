# M12 — WordPress plugin identity and package preflight checkpoint

**Checked:** 2026-12-23 (read-only WordPress plugin inventory and public-source lookup)  
**Scope:** WordPress installed plugin inventory including must-use/drop-in entries; stored update data only (update check skipped); public web search for the exact active plugin identifier and product name. No plugin files, settings, CRM records, call data, secrets or customer information were accessed or changed.

## Verified WordPress evidence

- WordPress returned **22 plugin/drop-in entries** and **no warnings**.
- **Legacy Liam:** identifier `liam/liam.php`; version 0.2.0; status **inactive**; modified metadata 2026-06-03T02:10:47Z.
- **Distinct Liam CRM:** identifier `liam-crm/liam-crm.php`; version 2.1.5; status **active**; author metadata: Hamid Ketabforoosh; modified metadata 2026-12-21T16:01:51Z. Its installed-plugin description identifies a WordPress CRM hub associated with Telefonchy VoIP API Pull/Webhook, marketing leads/tasks, WooCommerce order matching and Telegram alerts. The description is metadata, not proof those integrations work.
- **UpdraftPlus:** `updraftplus/updraftplus.php`, version 1.26.17, **active**. Plugin activation does not prove a current backup exists or that restore is possible/tested.
- **Telefonchy:** no matching standalone plugin entry in the 22 returned records. This does not rule out an external account/service or a connection implemented by Liam CRM.
- The WordPress inventory was retrieved with `include_mu_dropins=true` and `skip_update_check=true`; this is not a fresh vulnerability/update assessment.

## Package provenance lookup

A public web search on 2026-12-23 for the exact plugin identifier `liam-crm/liam-crm.php` and the name “Liam CRM” with “Telefonchy” returned no results. This provides **no public corroboration** of the package source or release. It does not prove the plugin is illegitimate; it may be private/custom. No ZIP, vendor release page, source repository, checksum or trusted provenance was supplied.

## Reconciliation

The 2026-12-18 checkpoint recorded legacy `liam/liam.php` v0.2.0 as active. The 2026-12-22 and 2026-12-23 inventories instead show it inactive and a distinct `liam-crm/liam-crm.php` v2.1.5 active. The earlier active-status claim for v0.2.0 is superseded. No relationship between the two plugin identities is inferred.

## Interpretation and remaining blockers

The active Liam CRM package identity and installed status are now re-confirmed from WordPress, but **package authenticity and operational readiness remain unverified**. Plugin inventory and description do not establish configuration correctness, CRM roles/permissions, data retention/deletion controls, API/webhook health, or telephony routing. Backup/restore evidence is also missing.

Required evidence:
1. Trusted source/release artifact for `liam-crm/liam-crm.php` v2.1.5 with provenance and integrity/checksum; clarify whether legacy Liam is related or obsolete.
2. Confirmed target environment and least-privilege read-only access to relevant non-secret configuration.
3. Current backup plus tested restore path, or verified staging environment.
4. CRM field purposes, access roles, retention/deletion and audit controls.
5. Telefonchy account and number ownership, API/webhook status, routing, business hours, consent/no-contact handling and failure fallback.
6. Explicit owner approval before any production installation, activation, configuration change, migration or live-call test.

## Safety boundary

No plugin was installed, activated, deactivated, updated or configured. No CRM records, phone numbers, credentials or call logs were opened. No calls, SMS, callbacks, migrations or external follow-ups were initiated. No paid service or subscription was used.

## Next action within M12

Obtain a trusted v2.1.5 release artifact/provenance and verify the package against it in a safe staging/read-only context. Do not infer authenticity from installed metadata alone. Continue to hold all production changes and live telephony tests pending explicit approval and the required safety evidence.
