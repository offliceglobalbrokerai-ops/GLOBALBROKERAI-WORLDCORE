# SaaS implementation backlog

This backlog is ordered by dependency and risk. It is not a claim that the items are implemented.

| Priority | Workstream | Deliverable / acceptance evidence | Gate |
|---|---|---|---|
| P0 | Repository/source baseline | One canonical source repository; reproducible build from tagged commit; ownership and third-party inventory | A |
| P0 | Security review | Threat model, endpoint/data inventory, secrets review, dependency scan, SBOM; critical/high issues remediated | A |
| P0 | Frontend release | Lockfile, pinned dependencies, production build, browser smoke/E2E tests | A |
| P0 | Data lifecycle | Migration, export, deletion, encrypted backup and restore drill | A |
| P1 | Identity | Verified accounts, MFA, secure recovery, session revocation, audit events | B |
| P1 | Single-tenant deployment | Repeatable deployment, TLS, secrets, monitoring, backup, incident runbook | B |
| P1 | Tenant authorization | Server-derived tenant context; repository-level scope; cross-tenant negative tests | C |
| P1 | Storage and queues | Tenant-scoped object paths, cache keys, search, jobs and worker permissions | C |
| P1 | Billing adapter | Signed webhook verification, idempotency, retries, reconciliation and test fixtures | C |
| P1 | Entitlements | Durable entitlement ledger; server-side checks; cancellation/refund/grace states | C |
| P2 | Metering and quotas | Auditable usage events, quotas, budget caps and abuse controls | C |
| P2 | Customer operations | Admin portal, support workflow, tenant export/deletion and incident communications | D |
| P2 | Scale validation | Load/capacity tests, failure injection, RPO/RTO and restore evidence | D |
| P2 | Legal/commercial | Terms, privacy notice, DPA where needed, refund rules, SLA and support policy | D |

## Non-negotiable invariants

- Free Core starts and remains useful without a cloud account or billing provider.
- No silent paid-provider fallback.
- No cross-tenant reads or writes.
- Paid features are authorized server-side.
- A payment provider outage cannot corrupt entitlement history or block Free Core data export.
- No plugin code is executed in-process as if manifest validation were a sandbox.
- No production/SaaS readiness claim without evidence for the relevant gate.

## Global country capability workstream

The country-aware global architecture is specified in the following documents:
- `docs/GLOBAL_COUNTRY_INTELLIGENCE_ARCHITECTURE.md`
- `docs/COUNTRY_PACK_SPECIFICATION.md`
- `docs/GLOBAL_INTEROPERABILITY_DATA_SOVEREIGNTY.md`
- `docs/COUNTRY_LAUNCH_PLAYBOOK.md`

| Priority | Workstream | Deliverable / acceptance evidence | Gate |
|---|---|---|---|
| P0 | Country-pack contract | Versioned schema, signature validation, policy precedence and deterministic test fixtures | A |
| P0 | Jurisdiction resolution | Auditable resolution from verified business, data origin, processing and recipient context; fail-closed for unknown high-risk scope | A/B |
| P1 | Localization foundation | Locale, currency, time-zone, address, number and document-format services; stable canonical identifiers | A |
| P1 | Data sovereignty | Data classification, region-aware storage, transfer decision records, backup/log/support path inventory | B/C |
| P1 | Connector SDK | Least-privilege connector contract, consent, schema mapping, idempotency, audit, revocation and sandbox tests | B |
| P1 | Country pilot packs | Research and reviewed pilot packs for US and France, then one additional EU market based on confirmed demand | B |
| P2 | Country operations | Named local review owner, source monitoring, effective-date management, quarterly re-review and rollback drills | C/D |
| P2 | Global interoperability | Canonical contracts for organizations, dataset offers, data requests, licences, orders and commissions | C |

Country count is not a launch metric. A country is production-approved only after legal/privacy, security, localization, integration, support and operational sign-off. Country packs cannot provide legal approval by themselves.

## Kernel architecture implementation sequence

The detailed contracts are specified in `docs/WORLDCORE_X_KERNEL_TECHNICAL_ARCHITECTURE.md`. This is a staged implementation plan, not a completion claim.

| Priority | Stage | Required evidence | Gate |
|---|---|---|---|
| P0 | K0 — canonical source baseline | One authoritative runtime tree, version inventory, migrations, dependency and test inventory | A |
| P0 | K1 — kernel contracts | Immutable request context, typed results/errors, module manifest, acyclic registry tests | A |
| P0 | K2 — persistence and audit ports | Module-owned repositories, migrations, append-only audit contract, SQLite tests | A |
| P1 | K3 — identity and tenant context | Server-derived membership context and cross-tenant negative tests | B/C |
| P1 | K4 — jurisdiction and policy ports | Resolver/evaluator integration, versioned decisions, fail-closed tests | B |
| P1 | K5 — domain integration | Data Governance, Data Exchange, Compliance and Trust integrated through published ports | B/C |
| P1 | K6 — connector isolation | Separate worker sandbox, egress/resource controls and isolation tests | B/C |
| P1 | K7 — commercial boundary | Server-side entitlement and metering; Free Core independent of billing | C |
| P2 | K8 — production gates | Frontend, security, SBOM, backup/restore, load, resilience and independent review evidence | D |

Do not begin K1 implementation until K0 establishes the canonical source baseline. Do not mark a stage complete based on documentation alone.

## K0 audit — aktuální blokátor

Audit `docs/K0_SOURCE_BASELINE_AUDIT_CS.md` ověřil rekurzivní Git tree větve `worldcore-development`: 14 souborů (1 README, 11 dokumentačních souborů, 2 JSON schémata), bez aplikačního runtime, dependency manifestu, test suite, migrací a frontendu. K0 je proto **BLOCKED / NOT COMPLETE**. Před K1 je nutné určit a dodat autoritativní runtime ZIP nebo větev a ověřit jeho verzi, původ a testovací postup. Tento audit nespouštěl Actions ani testy.
