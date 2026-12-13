# Decision record — 2026-12-12 — M12 read-only inventory

- Read-only WordPress inventory returned 20 installed plugin entries with no warnings.
- The Liam plugin (`liam/liam.php`) is listed as active, version 0.2.0. This is evidence of installation/activation only, not of correct CRM configuration or operational readiness.
- No Telefonchy plugin entry appeared in the returned inventory; do not infer that no external Telefonchy account exists.
- Keep M12 open. Remaining gates: artifact provenance/integrity, target environment, backup/restore or staging, CRM data permissions and retention, phone-number ownership, routing, consented test plan, and role separation.
- No site state changed. No installation, activation, deactivation, update, migration, CRM record access, call, SMS, or outbound follow-up was performed.
- Production changes and live-call testing require explicit approval.
