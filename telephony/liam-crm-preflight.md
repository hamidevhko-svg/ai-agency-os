# M12 — Liam CRM + Telefonchy Operational Preflight

**Status:** IN PROGRESS — documentation/preflight only  
**Date checked:** 2026-12-10  
**Scope:** Verify prerequisites for the CRM and missed-call workflow without installing, activating, changing production settings, or contacting anyone.

## Evidence available
- Project registry (2026-12-07) lists plugins/liam-crm.zip as the next item to install/verify and names Telefonchy missed-call follow-up.
- Existing operator workflow and telephony-agent spec define reception intake, role boundaries, consent, handoff and aggregate-only reporting.
- Existing follow-up rules permit at most one callback attempt during business hours when contact details and callback permission/context exist; one neutral message only where permitted; no repeated pressure; honor no-contact immediately.
- The current run did not inspect the website filesystem, plugin ZIP, WordPress plugin state, CRM records, Telefonchy connection or call logs.

## Readiness checklist
- [ ] Confirm exact ZIP exists at the documented path; record checksum, version, source and vendor; inspect package contents for unexpected code or secrets.
- [ ] Confirm target WordPress site/environment and named administrator; confirm least-privilege access.
- [ ] Confirm current backup and tested restore path; use staging first where available.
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
Verify the artifact and non-production environment read-only. If those cannot be inspected with existing authorized access, report the exact access blocker and wait. Do not install, activate, migrate data, initiate calls/messages or bypass permissions.
