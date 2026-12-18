# GLOBALBROKERAI WORLD CORE X — Global Country Intelligence Architecture

Status: **architecture specification / not yet implemented as a runtime module**  
Target: country-aware global operation without fragmenting the shared core  
Compatibility: preserve the local-first Free Core and separate hosted/enterprise deployments

## 1. Product principle

WORLD CORE X is not a Czech application translated into other languages. It is a globally reusable platform with:

- one shared, jurisdiction-neutral core;
- versioned country and regional policy packs;
- localized user experiences and business workflows;
- connector adapters for systems already used in each market;
- explicit data-residency and cross-border transfer controls;
- a common interoperability model for authorized international collaboration.

The platform must adapt to local users and rules. It must not assume that every country uses the same language, currency, tax model, identity provider, accounting software, business registry, data-hosting location or commercial practice.

## 2. Architectural layers

1. **Global Core** — identity primitives, organizations, workflow engine, audit events, permissions, canonical data contracts, plugin lifecycle and API conventions.
2. **Regional Policy Overlay** — supranational rules and shared regional requirements (for example, EU-level rules). It supplements, never silently replaces, national rules.
3. **Country Pack** — country-specific legal requirements, locale, currency, document conventions, business identifiers, local workflows and approved integrations.
4. **Industry Pack** — optional sector rules and workflows, such as AI data licensing, manufacturing, healthcare or financial services. Sector packs cannot weaken country or global controls.
5. **Connector Layer** — versioned adapters to local ERP, CRM, accounting, identity, e-signature, public registry and data-provider systems.
6. **Tenant Configuration** — customer-selected features, approved regions, retention choices, connectors and delegated permissions.
7. **User Experience** — language, formatting, accessibility, terminology, notifications and role-specific workspaces.

Effective policy is the strictest applicable combination of global baseline, regional overlay, country pack, industry pack and tenant contract. A lower layer cannot override a higher-priority prohibition.

## 3. Jurisdiction resolution

Do not infer the governing jurisdiction from UI language, IP address or a user-editable country field alone.

Resolve applicable jurisdictions from verified business establishment, contracting entity, user/data-subject context, data origin, processing location, customer configuration and the specific transaction. A transaction can involve multiple jurisdictions.

Store the resolution as an auditable decision:
- jurisdiction identifiers and roles (customer establishment, data origin, processing location, recipient, etc.);
- evidence sources and verification status;
- policy-pack versions used;
- decision timestamp and expiry/review date;
- unresolved questions and required human approvals.

If the relevant jurisdiction or policy is unknown, stale or conflicting, block the affected regulated/high-risk operation and route it for review. Do not block unrelated local Free Core functions.

## 4. Country Pack contract

Each country pack is a versioned, signed, reviewable package. Its manifest must identify:
- stable country/territory code and display names;
- supported languages (BCP 47), currencies (ISO 4217), time zones (IANA);
- version, schema version, publication date, effective date and review date;
- source references, source dates, responsible reviewer and approval state;
- applicable regional overlays and known conflicts;
- data residency/transfer capabilities and constraints;
- enabled workflows and required evidence;
- connector identifiers, versions and permission scopes;
- test suite and compatibility range;
- rollback version and deprecation policy.

Country packs are configuration and policy data by default, not arbitrary executable code. Any executable connector is separately signed, permission-scoped, sandboxed and reviewed.

## 5. Policy lifecycle and governance

Pack states: draft → research → legal review → security/privacy review → approved → staged → active → superseded/withdrawn.

A policy update must be:
1. sourced from an authoritative regulator or qualified local counsel;
2. recorded with source, publication date and effective date;
3. mapped to affected workflows and data categories;
4. reviewed by an accountable human;
5. tested against positive and negative fixtures;
6. signed and released with an immutable version;
7. monitored after activation, with rollback available.

AI may monitor sources, summarize changes and propose updates. AI output is not legal approval and cannot publish a binding policy change by itself.

## 6. Data sovereignty and cross-border controls

- Classify data by sensitivity, origin, owner, purpose, legal basis/permission, retention and residency requirement.
- Keep tenant data region-scoped where required and technically feasible.
- Apply transfer controls before replication, support access, analytics, backups, logs, search indexing or AI processing.
- Record destination, recipient, purpose, transfer mechanism/approval and policy version for permitted transfers.
- Do not use customer data to train shared models by default.
- Do not expose personal or confidential data in telemetry.
- Support export, correction and deletion workflows subject to lawful retention obligations.
- Backups, disaster recovery and support tooling are part of the data-location inventory.

## 7. Localization

Localization is not just translation. Support locale-specific:
- language and terminology;
- dates, numbers, addresses, names and calendars;
- currencies, rounding and tax presentation;
- time zones and business calendars;
- document templates, invoice fields and signature flows;
- accessibility and right-to-left layouts where relevant;
- local help, support hours and notification channels.

Use stable internal identifiers and canonical values; never use translated labels as database keys.

## 8. Connector architecture

Connectors implement a common contract:
- declared capabilities and supported versions;
- least-privilege scopes and explicit customer consent;
- secret references (never secrets in configuration or logs);
- input/output schema validation and canonical mapping;
- idempotency, retries, rate limits and circuit breakers;
- data classification and transfer checks;
- audit events and health status;
- test fixtures, sandbox mode and revocation path.

A connector failure must not corrupt canonical records or silently send data through an unapproved alternative.

## 9. Country activation gates

A country cannot be marked production-ready until:
- local legal/privacy review is recorded for the intended product scope;
- data residency and transfer paths are documented;
- localization is reviewed by a competent speaker;
- required local integrations are tested;
- security and tenant-isolation tests pass;
- support, incident, retention and deletion procedures are defined;
- a named local or regional owner accepts ongoing review responsibility.

A country may be listed as **research**, **private pilot**, **limited availability** or **production approved**. Never imply global legal availability merely because the software can be translated.

## 10. Free Core invariant

The local Free Core remains useful without a cloud account, billing provider, remote licence server or paid AI provider. Country packs used by Free Core must be locally installable where practical. Cloud-only checks must not disable local data access or export.

## 11. Implementation sequence

- C0: define schemas, identifiers, policy precedence and country-pack validation.
- C1: build pack registry, signature verification, versioning and audit trail.
- C2: implement locale/currency/time-zone layer and country selection.
- C3: implement jurisdiction resolution and fail-closed policy decisions.
- C4: add data residency and cross-border transfer enforcement.
- C5: add connector SDK and first local adapters.
- C6: pilot the US, France and one additional EU country based on verified customer demand.
- C7: scale country coverage using a repeatable research, review and activation process.

## 12. Explicit non-goals

This architecture does not claim that every country is legally covered, that all connectors exist, that data may be transferred globally, or that regulatory compliance is achieved automatically. Each country, industry and use case requires evidence and review.
