# WORLD CORE X — Kernel Technical Architecture and Module Contracts

Status: **technical target contract; implementation and runtime integration are not implied**
Parent: docs/WORLDCORE_X_MASTER_REFERENCE_ARCHITECTURE.md
Compatibility: local-first Free Core, optional hosted SaaS, enterprise self-hosted
Rule: this document defines boundaries and acceptance contracts. It does not claim that every interface, service or adapter exists in the current source tree.

## 1. Kernel responsibility

The Kernel is the small, stable orchestration and contract layer between product modules. It owns:
- canonical request context and correlation metadata;
- module registration and dependency validation;
- versioned event envelope conventions;
- policy/authorization extension points;
- lifecycle coordination and health reporting;
- capability discovery without granting authority;
- deterministic error and result contracts.

The Kernel does **not** own:
- country-specific legal rules;
- customer business data or domain-specific persistence;
- payment-provider state;
- connector credentials or arbitrary connector execution;
- autonomous legal decisions;
- a remote licence dependency for Free Core.

Keep the kernel small. Domain logic belongs in bounded-context modules and must not be copied into a central "god service".

## 2. Dependency direction

Allowed dependency direction:

`API / UI adapters → Application use cases → Domain modules → Kernel contracts`

Infrastructure adapters implement ports defined by application/domain contracts:

`Infrastructure adapters → declared ports`

The Kernel must not import concrete database drivers, payment SDKs, cloud SDKs, UI frameworks, or country-specific modules. Domain modules may depend on stable Kernel contracts but must not import each other's private persistence or internal implementation.

Forbidden:
- circular imports between domain modules;
- direct SQL against another module's tables;
- passing raw HTTP request objects into domain logic;
- using caller-supplied tenant IDs as trusted authorization context;
- module-to-module calls that bypass declared application ports;
- connector execution in the API process.

## 3. Canonical contracts

### 3.1 RequestContext

Required immutable fields:
- `request_id`: unique request identifier;
- `correlation_id`: cross-service trace identifier;
- `principal_id`: authenticated actor or explicit system principal;
- `tenant_id`: server-resolved organization scope, nullable only for explicitly public/local system operations;
- `roles`: server-resolved role set;
- `scopes`: granted action/resource scopes;
- `auth_strength`: authentication assurance marker;
- `issued_at` and `expires_at`;
- `source`: local, API, worker, scheduled or administrative;
- `policy_context_ref`: reference to policy inputs/version, not a client-controlled override.

Rules:
- constructed only after authentication and membership resolution;
- immutable after construction;
- never deserialized directly from an untrusted request body;
- workers receive a validated job envelope and reconstruct/verify context;
- system principals are explicit, least-privileged and audited.

### 3.2 Result and error contract

Use a stable result shape with:
- success/failure outcome;
- typed machine-readable code;
- safe user-facing message;
- retryability indicator;
- correlation ID;
- optional structured field errors.

Do not expose stack traces, SQL, secrets, internal paths or cross-tenant existence details to clients. Domain errors are typed; transport adapters map them to HTTP or CLI responses.

### 3.3 Module manifest

Each module declares:
- stable module ID and semantic version;
- contract/API version range;
- purpose and bounded-context owner;
- required and optional dependencies;
- declared capabilities;
- required configuration keys (secret references only);
- migrations/schema ownership;
- startup/health hooks;
- data classification and egress declaration;
- compatibility and deprecation policy.

Registration validates identifiers, versions, dependency graph and declared capabilities. Registration is not authorization and does not enable external network access.

### 3.4 EventEnvelope

Required fields:
- event ID and schema version;
- event type;
- occurred-at and recorded-at timestamps;
- actor/principal and tenant scope;
- correlation and causation IDs;
- idempotency key where applicable;
- payload schema identifier;
- provenance and policy-decision references.

Events are append-only. Corrections use compensating events. Consumers must be idempotent and reject unsupported schema versions safely.

## 4. Module registry and lifecycle

Lifecycle:
1. discover installed module metadata;
2. validate manifest and compatibility;
3. resolve dependency graph and detect cycles;
4. validate configuration shape without printing secret values;
5. run module migrations only through the migration manager;
6. initialize modules in topological order;
7. expose readiness only after required dependencies are healthy;
8. stop modules in reverse dependency order;
9. record lifecycle transitions.

A failed optional module must not prevent unrelated Free Core functions from starting. A failed mandatory dependency prevents the dependent capability from becoming ready. Module registration never implies that the module is safe, legally approved, licensed or entitled.

## 5. Bounded-context ownership and ports

| Module | Owns | Exposes | Must not own |
|---|---|---|---|
| Identity & Trust | Principals, sessions, organizations, verification cases | Authentication/identity and membership ports | Country legal interpretation |
| Country Intelligence | Jurisdiction references, pack metadata, policy evaluation | Resolve/evaluate jurisdiction ports | User identity or billing |
| Compliance Intelligence | Regulatory source/change records and review state | Change evidence and review query ports | Legal advice or automatic compliance approval |
| Data Governance | Asset metadata, classification, provenance, purpose and retention | Governance and transfer assessment ports | Dataset ownership proof by assertion |
| Data Exchange | Requests, offers, matches, licence workflow | Exchange application API | Raw connector execution |
| Connector Control Plane | Manifests, consent, scopes, config refs and status | Connector management API | In-process arbitrary code execution |
| Connector Execution Plane | Isolated jobs and adapter runtime | Job execution/result port | Direct tenant authorization decisions |
| Commercial | Plans, subscriptions, entitlements and usage ledger | Entitlement/metering ports | Free Core startup dependency |
| Audit | Append-only security/business event records | Audit append/query port | Secret or unnecessary payload storage |
| Kernel | Context, registry, contracts, lifecycle | Shared stable contracts | Domain tables and business rules |

A module may query another module only through its published application port or read model. Cross-module transactions use explicit orchestration, outbox/inbox or compensating workflows rather than hidden shared-table writes.

## 6. Core application flows

### 6.1 Authenticated tenant operation
1. API adapter validates transport input.
2. Identity adapter authenticates principal.
3. Membership resolver loads tenant membership and role grants.
4. Context factory constructs immutable RequestContext.
5. Application use case validates action scope.
6. Relevant policy ports resolve jurisdiction and governance constraints.
7. Domain module executes through its own repository interface.
8. Audit event is appended.
9. Adapter serializes a safe result.

### 6.2 High-risk data transaction
1. Register metadata and provenance references.
2. Resolve owner/controller, purpose, source and destination context.
3. Evaluate data classification and applicable jurisdictions.
4. Gather independent rights, privacy and jurisdiction reviews.
5. Create a versioned licence record with explicit permitted uses.
6. Re-evaluate conditions immediately before delivery.
7. Authorize a separate transfer job only when all required controls pass.
8. Record delivery evidence, access expiry and post-delivery obligations.

Missing or stale evidence returns a review/deny outcome. It never silently defaults to allow.

### 6.3 Connector execution
1. Tenant admin selects a reviewed connector.
2. Control plane validates connector identity, country/sector applicability, scopes and consent.
3. Secret manager resolves a scoped secret reference only for the job.
4. Scheduler issues a short-lived, validated job envelope.
5. Isolated worker enforces filesystem, network, CPU, memory and time limits.
6. Worker returns a schema-validated result and provenance.
7. Application layer rechecks tenant/policy context before persistence.
8. Audit records execution, scopes, version, result and revocation state.

### 6.4 Paid capability execution
1. Authenticate and resolve tenant.
2. Request entitlement for a specific feature and scope.
3. Entitlement service reads durable server-side ledger.
4. Metering reserves quota/budget idempotently where needed.
5. Execute capability.
6. Append usage event and reconcile reservation.
7. On billing outage, preserve Free Core and customer export; paid operation follows explicit outage/grace policy.

## 7. Persistence contracts

- Each domain module owns its schema, migrations and repository interfaces.
- No other module writes directly to its tables.
- Every tenant-owned row is scoped by tenant ID and relevant foreign keys include tenant scope.
- Repository methods require a RequestContext or an explicit system scope; tenant ID is not a free-form optional filter.
- SQLite local mode and PostgreSQL hosted mode must satisfy the same behavioral contract.
- Database-specific behavior is isolated behind adapters and covered by contract tests.
- Audit, trust reviews, licences, entitlements and usage records use append-only or compensating-event semantics.
- Migrations are ordered, reversible where practical, and tested against supported prior versions.
- Secrets are stored outside ordinary domain tables; only opaque secret references are persisted.

## 8. Authorization contract

Authorization is deny-by-default and evaluates:
- authenticated principal;
- active tenant membership;
- role and resource scope;
- resource ownership/tenant scope;
- operation purpose;
- authentication strength for privileged actions;
- applicable policy and evidence requirements;
- paid entitlement only where the feature is explicitly paid.

UI visibility is never an authorization boundary. Background jobs revalidate the actor, tenant, scope and policy before side effects. Administrative break-glass access is separate, time-limited, MFA-protected and audited.

## 9. Policy decision contract

A policy decision response contains:
- outcome: `allow`, `allow_with_conditions`, `require_evidence`, `require_human_review`, or `deny`;
- stable reason codes;
- applicable policy IDs and versions;
- jurisdiction set and resolution evidence references;
- conditions and expiry;
- reviewer/sign-off references where applicable;
- decision timestamp and correlation ID.

A policy evaluator is deterministic for the same versioned inputs. It does not infer legal rules from natural language and does not certify compliance. Unknown, conflicting, expired or unreviewed rules cannot authorize a regulated/high-risk action.

## 10. API and event boundaries

- External API adapters are versioned independently from domain modules.
- OpenAPI and JSON Schemas are generated/validated against actual implementations.
- Internal application ports use typed request/response contracts.
- Event schemas are versioned; breaking changes require a new major schema version or an explicit migration strategy.
- Retries use idempotency keys; consumers maintain inbox/deduplication records.
- Outbox records are committed atomically with the domain change they announce.
- No raw database model is returned as a public API response.

## 11. Configuration and secrets

Configuration precedence is explicit: safe defaults → deployment config → tenant config where allowed. A tenant cannot override platform security invariants.

- Validate configuration at startup and report key names, never secret values.
- Secrets are opaque references resolved from OS secret store or deployment secret manager.
- No secrets in Git, ZIP packages, manifests, audit logs, error traces or telemetry.
- Local mode supports customer-managed secrets and does not require a cloud vault.
- Secret rotation and revocation must invalidate or expire dependent connector sessions.

## 12. Failure and degradation model

- Local Free Core remains operational if cloud, billing, remote identity, hosted telemetry or external AI providers are unavailable.
- A failed optional connector disables only that connector capability.
- A failed jurisdiction/compliance evidence source blocks only affected high-risk operations.
- A failed audit append blocks security-sensitive side effects if the action cannot be safely audited.
- Queue retries are bounded, backoff-controlled and dead-lettered with operator visibility.
- External calls have explicit timeout, circuit-breaker and egress policies.
- No hidden retry may create duplicate payment, licence, delivery or commission side effects.

## 13. Required contract test suites

| Suite | Minimum acceptance tests |
|---|---|
| Kernel contracts | Manifest validation, version compatibility, dependency cycles, lifecycle, typed errors |
| Context & authorization | Forged tenant rejection, membership revocation, role/scope checks, privilege escalation |
| Persistence | SQLite/PostgreSQL contract parity, migration upgrade, tenant-scoped foreign keys |
| Events | Schema compatibility, duplicate delivery, outbox atomicity, ordering assumptions |
| Policy | Determinism, deny precedence, stale/unknown policy, evidence and reviewer requirements |
| Data governance | Purpose mismatch, rights gaps, retention, deletion, transfer denial |
| Data Exchange | Cross-tenant isolation, independent review, delivery separate from licence approval |
| Connectors | Scope minimization, consent, egress denial, sandbox escape attempts, timeout/resource limits |
| Commercial | Forged payment redirect rejection, webhook signature, idempotency, entitlement revocation |
| Resilience | Provider outage, queue retry, audit failure, backup restore, export during billing outage |

## 14. Definition of done for kernel architecture

Architecture is considered specified when:
- [ ] Every module has one bounded-context owner and published port.
- [ ] Dependency graph is acyclic and enforced in CI/local tests.
- [ ] RequestContext is immutable and server-derived.
- [ ] Event, error, module-manifest and policy-decision contracts are versioned.
- [ ] Domain persistence is isolated behind module-owned repositories.
- [ ] Tenant scope is mandatory on every tenant-owned data path.
- [ ] Connector control plane and execution plane are separate.
- [ ] Paid entitlements are separate from authentication and Free Core.
- [ ] Failure behavior is explicit and preserves local Free Core.
- [ ] Contract tests exist for every published port.
- [ ] A capability matrix maps each contract to implemented/tested code and evidence.

## 15. Implementation sequence

**K0 — Source baseline:** identify canonical runtime tree, package versions, migration state, dependency inventory and test commands.

**K1 — Kernel contracts:** implement RequestContext, typed results/errors, module manifest, registry and dependency graph validation.

**K2 — Persistence and audit ports:** define repository interfaces, migrations, audit append contract and SQLite contract tests.

**K3 — Identity and tenant context:** derive context from authenticated membership and enforce it at API and repository boundaries.

**K4 — Policy and jurisdiction ports:** connect country resolver and policy evaluator through stable interfaces; fail closed for unresolved high-risk operations.

**K5 — Domain integration:** integrate Data Governance, Data Exchange, Compliance and Trust through published ports and event contracts.

**K6 — Connector isolation:** build a separate worker execution boundary; manifest checks alone are insufficient.

**K7 — Commercial boundary:** add entitlement, metering and billing adapters without making Free Core depend on them.

**K8 — Production gates:** frontend build, dependency/SBOM/security checks, cross-tenant testing, backup/restore, load and failure tests, independent review.

Do not skip K0. Do not claim a later stage is complete because its design document exists.

## 16. Current state and evidence discipline

This document is a technical contract for the target system. It does not establish that:
- a canonical runtime source tree is present in this repository;
- these interfaces have been implemented;
- the separately prepared modules are integrated;
- all tests pass as one complete suite;
- SaaS tenant isolation, billing, connector sandboxing or production operations are ready.

For each release, maintain an evidence matrix with statuses: **implemented and tested**, **implemented but incompletely tested**, **specified only**, **not implemented**, **externally dependent**. Link each claim to commit, test command/output and artifact hash.

Architecture next gate: **K0 — canonical source baseline and module inventory**.
