# Decision Record — 2026-12-28 — M12 WordPress inventory recheck

## Evidence
An authorized read-only WordPress plugin inventory was run with `include_mu_dropins=true` and `skip_update_check=true`. It returned 22 plugin/drop-in entries and zero warnings.

Relevant current metadata:
- `liam-crm/liam-crm.php`: active, v2.1.5, author metadata Hamid Ketabforoosh, modified 2026-12-21T16:01:51Z, auto-update disabled, no update offered.
- `liam/liam.php`: inactive, v0.2.0; distinct legacy plugin.
- `updraftplus/updraftplus.php`: active, v1.26.17; this does not prove a successful backup or restore.
- `easy-mcp-ai/easy-mcp-ai.php`: active v2.8.0, update v2.9.0 available.
- `woocommerce/woocommerce.php`: active v11.3.1, update v11.4.1 available.

The two available updates were not applied. The operation was read-only, and no approval to modify production plugins was given.

## Decisions
- Keep M12 open. The inventory is useful current evidence but does not satisfy package-integrity or operational acceptance gates.
- Keep Liam CRM v2.1.5 distinct from the inactive legacy Liam v0.2.0 plugin.
- Do not update Easy MCP AI or WooCommerce as part of this run; they are unrelated to the current M12 gate and require a separate approved maintenance action.
- Do not infer backup readiness from UpdraftPlus being active.
- Do not treat public Telefonchy API documentation as evidence of account access, token availability, service_id, number ownership, webhook security or routing.
- Keep secrets, raw phone/contact data and CDR payloads out of Slack and public GitHub records.

## Required next evidence
Obtain a trusted Liam CRM v2.1.5 release artifact/source and checksum through an already-authorized secure route, and confirm the non-production/Staging or least-privilege read-only target. Then verify package integrity and continue the remaining M12 gates: tested backup/restore, CRM data purpose/roles/retention/deletion, and Telefonchy account/number ownership, webhook authentication/replay protection and routing.
