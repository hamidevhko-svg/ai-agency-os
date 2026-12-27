# Milestone Tracker

- [x] M1 — Core/project initial registry (2026-11-29)
- [x] M2 — Project and commitment status cleanup (2026-11-29)
- [x] M3 — Daily check-in and realistic recovery rules (2026-12-01)
- [x] M4 — Privacy-safe financial framework and review (2026-12-01)
- [x] M5 — Missed calls and reception workflow (2026-12-01)
- [x] M6 — Campaign readiness audit (2026-12-01; NO-GO / PAUSED per Session 01 decision 2026-12-07)
- [x] M7 — AI Agent Factory content pipeline closed per 2026-12-07 registry; source Issue states conflict and require reconciliation
- [x] M8 — Sub-agent specs strengthened + GitHub Actions health-check workflow active (2026-12-07; automated LLM reporting paused pending API key)
- [x] M9 — Website pages and service content published per 2026-12-07 registry
- [x] M10 — Bale channel scheduled publishing automation live per 2026-12-07 registry
- [x] M11 — Product downloads/payment flow verification and money architecture page (2026-12-07)
- [ ] M12 — Liam CRM + Telefonchy operational preflight (started 2026-12-10; WordPress inventory last verified 2026-12-24: 22 plugin/drop-in entries, no warnings. Legacy liam/liam.php v0.2.0 inactive; distinct liam-crm/liam-crm.php v2.1.5 active; UpdraftPlus v1.26.17 active. Public Telefonchy API docs rechecked 2026-12-26: services endpoint requires customer-panel webservice-token and returns service_id, trunks/numbers, credit and extensions; calls endpoint requires webservice_token + service_id and returns call records, status, source/destination contact fields, timing, recording file identifier and call-cost fields; CDR webhook sends call metadata to a customer-configured endpoint. Fresh search found no trusted public release provenance/checksum for active Liam CRM v2.1.5. API documentation is not evidence of this account's token, service_id, number ownership, active connection, webhook security or routing. API/CDR payloads can contain personal/contact and call metadata; any future integration must apply field minimization, restricted access, retention/deletion controls, and keep raw phone/contact/CDR data and secrets out of Slack and public repository records. Package provenance/checksum, target non-production/read-only environment, backup/restore, CRM permissions/retention, Telefonchy account/number ownership, webhook/API health and routing remain unverified. No API request, plugin/configuration/data change, call or message performed.)

Next: obtain from the owner or an existing authorized source the trusted release artifact/source and checksum for active Liam CRM v2.1.5, plus confirmation of the target non-production/read-only environment. Only then verify package integrity and proceed through the remaining M12 gates. Before any API/CDR ingestion, approve a minimal field map, retention/deletion policy, access controls and webhook authenticity/replay protections. No installation, activation, configuration change, data migration, live calls or outbound follow-up without explicit approval.

Tracker note: M7 completion claims in this tracker/project registry conflict with open Issue states in hamidevhko-svg/ai-agent-factory observed 2026-12-10. Treat issue state as unresolved metadata, not proof of publication or non-publication; reconcile against live URLs and approval records before changing issue states.
