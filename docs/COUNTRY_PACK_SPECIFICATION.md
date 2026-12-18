# Country Pack Specification — WORLD CORE X

Status: **implementation contract proposal**  
Purpose: make country support modular, auditable, testable and safe to update.

## 1. Package layout

A country pack is a data-first directory or signed archive:

```text
country-packs/
  US/
    manifest.yaml
    locale/
    policy/
    workflows/
    connectors/
    documents/
    tests/
    CHANGELOG.md
  FR/
    manifest.yaml
    locale/
    policy/
    workflows/
    connectors/
    documents/
    tests/
    CHANGELOG.md
```

The example paths describe the target layout, not files already present in the application.

## 2. Manifest fields

Required manifest fields:
- `pack_id`: stable identifier such as `country.US`;
- `country_code`: ISO 3166-1 alpha-2 code where applicable;
- `pack_version`: semantic version;
- `schema_version`: country-pack schema version;
- `status`: draft, review, approved, staged, active, deprecated;
- `published_at`, `effective_from`, `review_due_at`;
- `default_locale`, `supported_locales`;
- `currencies`, `time_zones`;
- `regional_overlays`;
- `sources`: authoritative source title, issuer, URL/reference, publication/effective dates and retrieval date;
- `review`: reviewer role, approval reference and decision timestamp;
- `capabilities`: feature/workflow identifiers;
- `connectors`: connector IDs, versions and required scopes;
- `data_rules`: classifications, residency regions, transfer controls and retention profiles;
- `compatibility`: supported core/API versions;
- `signature`: signer identity, algorithm and detached signature reference.

No credentials, API secrets, private keys or customer records may be included in a pack.

## 3. Policy rule model

Each rule must include:
- stable `rule_id`;
- jurisdiction and scope;
- affected data categories and operations;
- condition expressed in a constrained, versioned policy language;
- decision: allow, deny, require_evidence, require_human_review;
- severity and rationale;
- authoritative source and citation metadata;
- effective and expiry/review dates;
- required audit fields;
- test fixture references.

Rules must be deterministic and explainable. Do not execute arbitrary scripts from a policy pack. Unknown operators, invalid schemas, expired mandatory review dates or unverifiable signatures cause activation to fail.

## 4. Precedence

Evaluate applicable controls in this order:
1. global security and privacy baseline;
2. applicable supranational/regional overlay;
3. all applicable national rules;
4. applicable industry rules;
5. tenant contract and configuration;
6. user permissions.

A deny or mandatory review at any higher layer cannot be overridden by a lower layer. Where rules conflict or the jurisdiction is uncertain, return `require_human_review` or deny the affected operation.

## 5. Runtime decision response

Every policy evaluation should return:
- decision;
- reason codes;
- applicable jurisdictions;
- rule IDs and pack versions;
- missing evidence;
- required approvals;
- evaluation timestamp;
- correlation/audit ID.

Do not return sensitive source data or internal secrets in policy explanations.

## 6. Validation pipeline

Before a pack can be staged:
- schema validation;
- signature and signer trust validation;
- semantic version and compatibility validation;
- source metadata completeness;
- expiry/review-date checks;
- duplicate and contradictory rule checks;
- connector permission review;
- positive and negative policy tests;
- localization completeness checks;
- security scan of any executable connector;
- human legal/privacy approval for intended market scope.

Production activation requires staged smoke tests, audit verification and a rollback target.

## 7. Example manifest (illustrative only)

```yaml
pack_id: country.FR
country_code: FR
pack_version: 0.1.0
schema_version: 1
status: draft
published_at: 2027-01-01
effective_from: null
review_due_at: null
default_locale: fr-FR
supported_locales:
  - fr-FR
currencies:
  - EUR
time_zones:
  - Europe/Paris
regional_overlays:
  - region.EU
sources: []
review:
  status: not_reviewed
capabilities: []
connectors: []
data_rules: []
compatibility:
  core_api: ">=0.5,<1.0"
signature:
  status: unsigned
```

This example is intentionally unsigned and not approved. It is not a legal policy for France and must never be activated in production.

## 8. Compatibility and rollback

- Core must reject unsupported schema versions.
- Packs are immutable after publication; corrections require a new version.
- Activation records include actor, time, prior version and reason.
- Rollback restores the prior approved version, not an unreviewed configuration.
- Emergency revocation must disable affected operations safely and create an audit event.
- A pack update must not run arbitrary migrations against tenant data without a separately reviewed migration plan.

## 9. Security requirements

- Verify signatures before parsing executable content.
- Parse YAML/JSON safely with bounded size, depth and aliases.
- Treat all pack content and external source text as untrusted data.
- Enforce connector permissions server-side.
- Never let a country pack grant itself broader access to tenant data.
- Do not store secrets in pack archives.
