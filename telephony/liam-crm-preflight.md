# M12 — Liam CRM + Telefonchy Operational Preflight

**Status:** IN PROGRESS — documentation/preflight only  
**Latest evidence check:** 2026-12-29

## Evidence available
- Authorized WordPress read-only plugin inventory on 2026-12-29: 22 plugin/drop-in entries, zero warnings.
- Active plugin: liam-crm/liam-crm.php v2.1.5; author metadata Hamid Ketabforroosh; main file modified 2026-12-21T16:01:51Z; auto-update disabled; no update offered.
- Distinct legacy plugin liam/liam.php v0.2.0 is inactive.
- UpdraftPlus v1.26.17 is active; no backup/restore evidence was inspected or returned.
- Easy MCP AI is active at v2.9.0 with no update offered. The 2026-12-28 inventory recorded v2.8.0 with v2.9.0 available; this run does not establish who/when applied the update.
- WooCommerce v11.3.1 has v11.4.1 available; Insert Headers and Footers v2.4.3 has v2.4.4 available. No update was applied.
- No separate Telefonchy WordPress plugin appeared in the current inventory.
- Public Telefonchy GitHub organization page lists webservice-document and webservice-php. Exact public searches did not identify a matching Liam CRM v2.1.5 release artifact/checksum. Absence of public corroboration does not prove invalidity; private distribution remains possible.

## Readiness checklist
- [ ] Confirm exact Liam CRM ZIP/source artifact, trusted source/vendor, version and checksum; inspect package contents for unexpected code or secrets.
- [ ] Confirm target WordPress site/environment and named administrator; use Staging or least-privilege read-only access.
- [ ] Confirm current backup and tested restore path; use Staging first where available.
- [ ] Review plugin compatibility, maintenance status, required PHP/WordPress versions and dependencies.
- [ ] Identify CRM data fields and lawful purpose; collect only minimum administrative data. Keep clinical notes, diagnoses and sensitive narratives out of CRM/marketing records.
- [ ] Confirm access controls, retention/deletion policy, audit trail, export controls and breach escalation owner.
- [ ] Verify Telefonchy account/number ownership, call routing, business hours, callback permissions, no-contact suppression and failure fallback.
- [ ] Define a test plan using consenting internal/test numbers only; do not contact clients during validation.
- [ ] Confirm receptionist/clinician/marketing/supervisor role separation and escalation path.
- [ ] Obtain explicit owner approval before production installation, activation, migration, settings changes or live-call testing.

## Operational acceptance criteria
1. No client callback unless caller contact details and callback permission/context are recorded in the private system.
2. At most one callback attempt during business hours; one neutral message only where permitted; stop on no response or no-contact request.
3. No diagnosis, treatment advice, outcome promises or improvised risk assessment by reception/automation.
4. Urgent safety concerns follow the clinic-approved local escalation protocol and reach the designated clinician; privacy complaints go to the supervisor.
5. Daily reporting is aggregate-only and excludes identifying/clinical details.
6. Manual fallback is documented if CRM/telephony integration is unavailable.

## Blockers / approval gates
- ZIP presence, provenance, version and integrity: **UNVERIFIED**.
- WordPress environment, backup/staging and administrator scope: **UNVERIFIED**.
- CRM installation/configuration and data-processing controls: **UNVERIFIED**.
- Telefonchy connection, routing and permissions: **UNVERIFIED**.
- Production changes and live calls: **NOT AUTHORIZED in this run**.

## Next bounded step
Obtain the trusted Liam CRM v2.1.5 artifact/source and checksum from the owner or an already-authorized source, and confirm a non-production/read-only target. If either cannot be inspected with existing authorized access, report the exact access blocker and wait. Do not install, activate, migrate data, initiate calls/messages or bypass permissions.

No plugin source files, ZIP contents, CRM records, credentials, call logs or webhook payloads were accessed during the 2026-12-29 check.
