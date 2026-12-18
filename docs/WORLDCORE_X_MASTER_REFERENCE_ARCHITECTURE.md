# WORLD CORE X — Master Reference Architecture

Status: **target architecture and implementation contract; not a claim of production readiness**
Baseline: repository documentation and the 0.4.0 evaluation/self-hosted package
Scope: global, local-first core; optional hosted SaaS; enterprise self-hosted deployments
Compatibility rule: preserve the Free Core without cloud account, billing, remote licence service, or paid AI provider.

## 1. Architecture decisions

1. One jurisdiction-neutral global core; country, regional and industry behavior is delivered through versioned, independently reviewable packs.
2. Free Core is a first-class product and must remain useful offline/local-first. Hosted services are optional extensions, not runtime dependencies of Free Core.
3. No silent paid-provider fallback. Provider selection, credentials, data egress and cost ceilings are explicit and user-controlled.
4. Every decision affecting access, data movement, licensing, or regulated workflows is attributable to a principal, policy version, evidence set and timestamp.
5. Fail closed for affected high-risk operations when identity, jurisdiction, rights, policy or transfer evidence is missing or stale. Do not disable unrelated local functions.
6. Documentation, schemas, prototypes and tests are not proof of production integration, legal approval, security certification or commercial availability.
7. No plugin or connector code executes in-process merely because its manifest validates. Execution requires a separately hardened isolation boundary.
8. The architecture is designed for global extensibility, but global scale and availability require measured capacity, regional operations and independent validation.

## 2. Deployment products and trust boundaries

### 2.1 Local Free Core
- Runs on customer-controlled equipment with local persistence (SQLite is the default baseline).
- Does not require cloud identity, billing, remote licence checks or paid AI services.
- Provides local administration, audit visibility, backup/export and deletion controls.
- Network access is opt-in per connector/provider and must be visible, scoped and revocable.
- A disconnected cloud or provider cannot make local core startup or local data export unavailable.

### 2.2 Hosted SaaS
- Separate deployment profile, control plane and operational responsibility.
- Authenticated identity is resolved to server-side organization membership; client-supplied tenant identifiers are never authoritative.
- Tenant context is immutable for the request/job and enforced at service, repository, database, cache, storage, search, queue, export and audit boundaries.
- PostgreSQL with row-level security is a recommended defense-in-depth target; RLS does not replace application authorization.
- No public multi-tenant launch until cross-tenant negative tests and operational gates pass.

### 2.3 Enterprise self-hosted
- Customer-controlled deployment with documented upgrade, backup, security, support and licence boundaries.
- May integrate with customer identity, key management, storage and observability.
- Does not require the hosted SaaS control plane for core operation.

## 3. Logical architecture layers

| Layer | Responsibility | Primary contracts |
|---|---|---|
| Experience | Web/UI, accessibility, localization, admin workspaces | UI API, locale profile |
| Edge/API | TLS, routing, request limits, rate limits, API versioning | OpenAPI, auth context |
| Identity & Trust | Authentication, sessions, organizations, verification workflow | Principal, membership, trust evidence |
| Tenant Context | Server-derived tenant and authorization scope | Immutable RequestContext |
| Global Kernel | Workflow orchestration, event contracts, policy hooks | Kernel API, event envelope |
| Domain Services | Data exchange, catalogues, licensing, collaboration, analytics | Versioned domain schemas |
| Jurisdiction Intelligence | Country/region resolution and policy packs | JurisdictionDecision |
| Compliance Intelligence | Regulatory source/change records and human review | ComplianceChange, Review |
| Data Governance | Classification, provenance, purpose, retention, rights | DataAsset, GovernanceDecision |
| Connector Runtime | Connector registry, scopes, mapping, execution isolation | ConnectorManifest, ConnectorJob |
| Persistence | Local SQLite; hosted PostgreSQL and scoped storage | Repository interfaces, migrations |
| Async Processing | Queues, workers, retries, idempotency | Signed/validated JobEnvelope |
| Commercial Services | Plans, billing adapter, entitlements, metering | Entitlement, UsageEvent |
| Operations & Security | Logs, metrics, traces, secrets, backup, incident response | Operational controls |

These are architectural boundaries. A listed layer is not necessarily implemented or connected in the current release.

## 4. Canonical request and authorization flow

1. Receive request at the API boundary; validate schema, size, version and rate limits.
2. Authenticate the principal using the configured identity provider or local identity mode.
3. Resolve organization membership and roles server-side.
4. Construct immutable request context: principal, tenant, roles, scopes, correlation ID and authentication strength.
5. Resolve applicable jurisdictions from verified context and evidence; never infer legal jurisdiction solely from UI language or IP address.
6. Classify data and determine purpose, origin, controller/owner, recipients, processing and storage locations.
7. Load compatible, signed and currently approved policy-pack versions from a trusted registry.
8. Evaluate authorization and policy deterministically. Unknown, stale, conflicting or missing evidence routes the affected high-risk action to human review or denial.
9. Execute only through tenant-scoped repositories and approved connector/provider scopes.
10. Record decision inputs, versions, evidence references, outcome and actor in an append-only audit trail.
11. Return the minimum necessary response; redact secrets and sensitive payloads from logs.
12. For asynchronous work, enqueue a validated job envelope carrying tenant scope, actor, purpose, policy version, idempotency key and expiry. Worker revalidates authorization before execution.

## 5. Global jurisdiction and policy model

Effective constraints are the strictest applicable combination of:
- global platform security and safety baseline;
- supranational/regional overlay;
- country or territory pack;
- subnational overlay where applicable;
- industry/sector pack;
- customer contract and tenant configuration.

A lower-level pack cannot weaken a higher-level prohibition. A transaction may involve multiple jurisdictions and roles (establishment, data origin, data-subject context, processing, storage, recipient and transaction location).

Each policy decision records:
- all resolved jurisdiction identifiers and their roles;
- source evidence and verification status;
- policy pack IDs, versions, signatures and review dates;
- operation, data classes, purpose and destination;
- result (allow, conditional allow, evidence required, human review, deny);
- timestamp, expiry and reviewer when applicable.

Unknown or stale policy blocks only the affected regulated/high-risk action. Policy engines are deterministic rule evaluators, not autonomous legal advisers.

## 6. Country, regional and industry pack lifecycle

Pack lifecycle: draft → research → legal/security review → approved → staged → active → deprecated/withdrawn.

Required controls:
- strict schema validation and compatibility declaration;
- stable IDs, semantic versioning and immutable release artifacts;
- provenance for every rule and source;
- independent legal and security review where relevant;
- cryptographic signature verification against a managed trust store before activation;
- effective dates, review-due dates and revocation/rollback path;
- deterministic fixtures and negative tests;
- explicit jurisdiction/sector coverage and known gaps.

A signature field or callback interface alone is not a production trust store. Unsigned or unapproved research packs cannot authorize regulated operations.

## 7. Data governance and lifecycle

Every managed data asset should carry, where applicable:
- stable asset ID, schema/version and source-system identifiers;
- owner/controller, authorized distributor and custody/processing roles;
- origin, collection method, provenance and quality evidence;
- classification and personal/sensitive/regulated status;
- declared purpose and permitted operations, including AI training/evaluation;
- licence, territory, term, sublicensing and onward-transfer conditions;
- lawful-basis or consent evidence where applicable, without treating a declaration as proof;
- storage/processing regions, subprocessors and access paths;
- retention, deletion, legal hold and backup-expiry requirements;
- derived-data/model-output constraints and audit references.

Lifecycle: discover → register metadata → classify → verify provenance/rights → approve purpose → authorize processing/transfer → monitor use → expire/revoke → delete or retain under documented legal hold.

Metadata listing is not proof of ownership or licensing authority. Rights, privacy and jurisdiction review must be evidence-backed and independent of the submitter. Dataset bytes are not transferred by metadata matching alone.

## 8. Data Exchange and transaction workflow

1. Provider registers a metadata-only offer with categories, purpose, territory, licence terms and evidence references.
2. Requester submits a purpose- and jurisdiction-scoped request.
3. Matching reveals only authorized metadata within tenant and sharing boundaries.
4. Due diligence reviews rights, privacy, security, provenance and jurisdiction independently.
5. Contract/licence records define parties, purpose, territory, term, sublicensing, retention, deletion and permitted AI uses.
6. Delivery authorization is a separate state requiring explicit evidence and transfer controls.
7. Secure transfer occurs through an approved channel with integrity checks, access expiry and audit.
8. Usage, revocation, incident, deletion and dispute events remain auditable.

No caller-supplied boolean, UI flag or successful payment redirect is proof of review, rights, delivery or entitlement.

## 9. Connector and integration architecture

Connector lifecycle: discovered → reviewed → configured → consented → enabled → monitored → suspended/revoked.

Manifest requirements:
- immutable connector ID and version;
- publisher identity and integrity/signature metadata;
- declared capabilities, scopes, data classes and jurisdictions;
- endpoint allowlists and egress policy;
- secret references only (never secret values in manifests/logs);
- schema mapping and provenance rules;
- timeout, retry, idempotency and rate-limit policy;
- health, audit, revocation and compatibility metadata.

Execution must use a separate process/container/worker sandbox with least privilege, resource quotas, filesystem restrictions, network egress controls and secret isolation. Manifest validation is not a sandbox. No connector is enabled by default.

## 10. Identity, organization and trust

- Authentication establishes a principal; authorization is evaluated separately.
- Organization membership and role grants are server-side and tenant-scoped.
- Privileged actions require MFA/step-up authentication in production deployments.
- Session rotation, revocation, secure recovery, rate limiting and audit are mandatory production controls.
- Organization verification is a workflow and evidence ledger; an internal verified state is not equivalent to external KYC/AML, sanctions screening or government-registry confirmation.
- Reviewers must be independent of the submitter and their permissions must be auditable.

## 11. SaaS billing, entitlements and metering

- Billing provider is an adapter, not the source of truth for application authorization.
- Verify webhook signatures against the raw body; persist idempotently before state transition.
- Maintain append-only entitlement and usage ledgers with tenant, feature, scope, source, status and effective dates.
- Check entitlements server-side at the moment of paid execution.
- Model trial, active, past-due, grace, cancelled, refunded, disputed and provider-outage states.
- Enforce quotas, budget caps and abuse controls.
- Billing outage must not disable Free Core or block export of customer-owned data.
- No production billing or licence service is implied by this specification.

## 12. Localization and international interoperability

Use canonical internal identifiers and locale-aware presentation. Support BCP 47 language tags, ISO currency codes, IANA time zones, locale-aware dates/numbers, address models, document formats and right-to-left layouts. Do not use translated display labels as database identifiers.

Interoperability contracts preserve source identifiers, source timestamps, mapping versions, provenance and permitted extension fields. Connectors integrate with existing CRM, ERP, accounting, identity, registry, e-signature, storage and payment systems only after provider API, contractual and security review. Do not claim an integration until it is implemented and tested.

## 13. Persistence, consistency and event contracts

- SQLite is the local Free Core baseline; hosted deployments use a production database such as PostgreSQL.
- All schema changes are versioned migrations with upgrade and rollback strategy.
- Tenant-owned records carry tenant scope; composite constraints prevent cross-tenant references.
- Audit and financial/entitlement ledgers are append-only; corrections are compensating events, not silent mutation.
- Events include event ID, schema version, timestamp, actor, tenant scope, correlation ID, causation ID and idempotency key.
- Outbox/inbox patterns are recommended for reliable event delivery.
- Backups are encrypted, access-controlled and regularly restore-tested.
- Deletion workflows account for replicas, backups, derived data, search indexes and legal holds.

## 14. Security and privacy baseline

Threat model: account takeover, broken object-level authorization, tenant escape, SSRF, injection, malicious files, secret leakage, replay, supply-chain compromise, connector abuse, data exfiltration and denial of service.

Required controls before external production:
- TLS, managed secrets, key rotation and least privilege;
- secure password hashing, MFA, session revocation and recovery;
- strict CORS/CSRF, request validation, upload limits and rate limits;
- tenant isolation tests across API, DB, cache, storage, search, queues, exports and logs;
- dependency pinning, vulnerability scanning, SBOM and signed release artifacts;
- privacy/data-flow inventory, retention and deletion controls;
- independent penetration test and remediation sign-off;
- vulnerability disclosure, incident response and security patch policy.

## 15. Reliability, observability and deployment

- Separate development, staging and production accounts, secrets and data.
- Repeatable deployment and infrastructure-as-code for hosted environments.
- Redacted structured logs, metrics, traces, health/readiness endpoints and alerting.
- Define SLOs, RPO/RTO, support coverage, maintenance and incident communications before GA.
- Encrypted backups, restore drills, regional failure planning and capacity/load testing.
- Data residency and regional hosting are deployment decisions requiring legal, privacy and operational review.
- No uptime, scale or SLA claim without measured evidence.

## 16. API and versioning principles

- Version public APIs and event schemas independently from UI releases.
- Validate requests and responses against published contracts.
- Use stable machine identifiers; never expose internal database keys as authorization.
- Use idempotency keys for retryable writes and payment/transfer workflows.
- Deprecate with a published window and compatibility tests.
- Keep error responses safe and non-revealing.
- Generate API documentation from the actual implementation; architecture examples are not executable contracts.

## 17. Release gates and acceptance evidence

### Gate A — Reproducible local core
- Canonical source tree and clean install/build from a tagged commit.
- Unit/integration tests, lint, dependency scan, SBOM and frontend production build.
- Migration, backup/restore, export and deletion tests.
- High/critical findings remediated; local Free Core works offline.

### Gate B — Single-tenant private deployment
- Repeatable isolated deployment, production identity, MFA, TLS and managed secrets.
- Monitoring, backups, restore drill and incident runbook.
- Scoped independent security assessment.

### Gate C — Multi-tenant SaaS beta
- Server-derived tenant context and tenant isolation across every data path.
- Cross-tenant negative tests for APIs, repositories, caches, storage, search, jobs, exports and logs.
- Billing webhook verification, entitlement ledger, metering, quotas and customer lifecycle.
- Privacy/legal review and regional data-flow assessment.

### Gate D — General availability
- No unresolved launch-blocking security findings.
- Load/failure tests, restore evidence, support, incident response, SLO/SLA and status communications.
- Published plan matrix, terms, privacy notices, DPA where needed and accurate limitations.
- Operational and legal sign-off for each launched jurisdiction and product capability.

## 18. Current implementation boundary (must be refreshed for each release)

The repository's architecture documents describe target boundaries. The 0.4.0 evaluation/self-hosted package and separately prepared development modules do not establish that all services are integrated or production-ready. Known gaps include canonical source consolidation, full runtime/API integration, complete frontend release evidence, production identity lifecycle, proven universal tenant isolation, billing/webhooks/entitlements, external KYC/AML, cryptographic pack trust store, real connector sandbox, production observability, backup/restore drills, independent penetration testing and country-by-country legal review.

Every release must publish a capability matrix with one of: **implemented and tested**, **implemented but not fully tested**, **specified only**, **not implemented**, **externally dependent**. Do not convert a design statement into a product claim.

## 19. Global rollout strategy

Do not attempt to activate every jurisdiction at once. Establish the global core and pack contracts, then pilot jurisdictions and sectors in controlled waves. For each launch jurisdiction require verified source inventory, local legal review, privacy/security review, language QA, support coverage, connector validation and operational sign-off. Expand only after pilot evidence and incident learnings are incorporated.

## 20. Architecture completion checklist

- [ ] Canonical source repository includes all intended runtime modules.
- [ ] Architecture decision records (ADRs) record accepted decisions and alternatives.
- [ ] Domain boundaries and dependency directions are enforced by tests.
- [ ] API, event, country-pack, policy and connector schemas are versioned.
- [ ] Local Free Core can operate without cloud, billing or remote licence.
- [ ] Tenant context and isolation are proven end-to-end before SaaS.
- [ ] Data governance and transfer authorization are evidence-backed.
- [ ] Country packs are cryptographically verified and legally reviewed before activation.
- [ ] Connector execution has a real OS/container isolation boundary.
- [ ] Billing and entitlements are idempotent, auditable and server-authorized.
- [ ] Frontend, accessibility, localization and supported-platform matrix are tested.
- [ ] Security, privacy, operations, backup/restore and incident gates are evidenced.
- [ ] Each launch jurisdiction has its own approval and support evidence.

Architecture status: **the reference architecture is documented; implementation and production acceptance remain gated by the evidence above.**
