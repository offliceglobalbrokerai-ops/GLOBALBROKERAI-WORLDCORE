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
