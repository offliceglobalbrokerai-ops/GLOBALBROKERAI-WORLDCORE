# WORLDCORE X — SaaS target architecture

Status: **architecture proposal, not an implemented SaaS service**  
Baseline: 0.4.0 evaluation package  
Decision: Free Core remains independently usable; hosted SaaS and enterprise self-hosting are separate deployment products.

## Product boundaries

### Free Core
- Runs locally without an account, billing connection, remote licence server or paid AI provider.
- Keeps local data export available.
- Does not silently route requests to a paid cloud provider.
- Remains usable if cloud, billing, identity or entitlement services are unavailable.

### Hosted SaaS
- Multi-customer hosted service, enabled only after tenant isolation, operational security and privacy gates pass.
- Each request is authenticated and bound to a server-derived tenant context.
- Tenant identity must never be accepted as authoritative from an untrusted request body or query parameter.
- Data access is scoped at the service and persistence layers, not merely hidden in the UI.

### Enterprise self-hosted
- Customer-managed deployment with separately defined support, update and licence terms.
- No assumption that the hosted control plane is required for Free Core operation.

## Logical service layout

1. Edge/API gateway: TLS termination, request size limits, rate limits, routing and security headers.
2. Identity service: verified identity, MFA, session rotation/revocation, recovery and organization membership.
3. Tenant context middleware: resolves organization membership from authenticated server-side identity and creates immutable request context.
4. Application services: kernel, task orchestration, intelligence, analytics and collaboration.
5. Entitlement service: server-side grants for paid capabilities, with explicit scope, source, start/end and audit history.
6. Billing adapter: payment-provider checkout and signed webhook ingestion; never trusts browser redirect parameters as proof of payment.
7. Usage metering: append-only usage events, idempotency keys, quotas and cost ceilings for billable hosted workloads.
8. Persistence: tenant-scoped repositories; PostgreSQL recommended for hosted operation. SQLite remains the local Free Core default.
9. Background workers: isolated queues and worker identities; tenant ID carried in signed/validated job envelopes.
10. Observability: redacted structured logs, metrics, traces, alerting and protected audit retention.

These are target boundaries. Their presence in this document does not mean they are implemented in release 0.4.0.

## Tenant isolation requirements

- Tenant context is derived from authenticated membership, never trusted directly from client-supplied tenant IDs.
- Every tenant-owned row includes a tenant/organization key and every repository operation requires tenant context.
- Database row-level security is recommended as defense in depth for PostgreSQL, with a restricted application DB role.
- Unique constraints and foreign keys include tenant scope where appropriate.
- Cache keys, object-storage paths, search indexes, queue messages, exports and audit queries must include tenant scope.
- Cross-tenant negative tests are mandatory for every endpoint and background job.
- Administrative break-glass access is separate, time-limited, MFA-protected and audited.
- Tenant deletion/export workflows must be tested, including backups and derived data retention rules.

## Security baseline before public SaaS

- Threat model covering account takeover, broken object-level authorization, tenant escape, SSRF, injection, secret leakage, replay, abuse and malicious plugin payloads.
- MFA for privileged users; secure password hashing; verified email; lockout/risk controls; session revocation.
- TLS everywhere, managed secrets, key rotation and least-privilege service identities.
- Strict CORS/CSRF policy appropriate to the chosen authentication mechanism.
- Request validation, upload limits, rate limiting, abuse detection and safe error responses.
- Dependency pinning, SBOM, vulnerability scanning, signed release artifacts and patch policy.
- Plugins remain inert unless executed by a separately hardened OS/container sandbox with resource, network and filesystem restrictions.
- Independent penetration test and remediation sign-off before onboarding external tenants.

## Billing and entitlement lifecycle

1. Customer authenticates and selects a plan.
2. Server creates a checkout session with a provider; client-supplied price/plan values are validated against server catalogue IDs.
3. Provider webhook signature is verified against the raw request body.
4. Webhook event is stored idempotently before applying state transitions.
5. Entitlement ledger records customer, tenant, feature, scope, source event, status, effective dates and audit metadata.
6. Every paid operation checks entitlement server-side at execution time.
7. Cancellation, refund, chargeback, grace period and provider outage have explicit state transitions.
8. Billing outage never disables Free Core or blocks export of customer-owned data.

Do not treat a UI flag, environment allowlist or successful checkout redirect as a production entitlement.

## Reliability and operations

- Separate development, staging and production environments and credentials.
- Infrastructure-as-code and repeatable deployment; no manual production-only configuration.
- Automated encrypted backups with documented retention and regular restore drills.
- Health/readiness checks, metrics, alerting, incident response and vulnerability disclosure process.
- Defined RPO/RTO, maintenance policy, support scope and SLA before selling managed service.
- Regional deployment and data residency only after legal, privacy and operational review.

## Recommended rollout gates

### Gate A — Local product hardening
- Complete source review, lint, dependency scan, SBOM and frontend production build.
- Verify clean install, upgrade, migration, export and backup/restore.
- Close high/critical findings; publish supported platform matrix.

### Gate B — Single-tenant private beta
- Deploy one isolated customer environment; no shared multi-tenant data plane yet.
- Add production identity, monitoring, backups and incident procedures.
- Validate security externally with a scoped penetration test.

### Gate C — Multi-tenant SaaS beta
- Complete tenant-context enforcement and data-path inventory.
- Pass cross-tenant authorization tests for API, DB, cache, storage, search, queues, exports and logs.
- Add billing webhooks, entitlement ledger, metering, quotas and customer lifecycle workflows.
- Complete privacy/legal review and operational readiness sign-off.

### Gate D — General availability
- Resolve all launch-blocking security findings.
- Sign off on restore drills, capacity/load tests, support process, SLA and incident response.
- Publish accurate plan matrix, limitations, privacy notice, terms and status page.

## Go-to-market recommendation

Start with a local Free Core and a paid, clearly scoped self-hosted evaluation/support offer. Run a private single-tenant managed pilot only after Gate B. Do not market a shared global SaaS or promise global scale until Gate C and Gate D are independently verified. Validate willingness to pay with pilot customers before fixing prices.

## Release 0.4.0 status

Release 0.4.0 is an evaluation/self-hosted source package. It does not include production checkout, recurring billing, a signed customer licence service, complete production identity lifecycle, proven universal tenant isolation, production operations or an independently certified plugin sandbox. This document is a target design and implementation plan, not evidence that these services exist.
