# Country Research and Launch Playbook — WORLD CORE X

Status: **operating procedure proposal**

## 1. Country readiness levels

- **Research** — market and legal research only; no customer production data.
- **Design partner** — named local partner validates workflows; synthetic or explicitly approved test data only.
- **Private pilot** — restricted customers, defined scope, documented approvals and monitored operations.
- **Limited availability** — selected use cases and customers, support and incident procedures active.
- **Production approved** — all country and global release gates signed off.
- **Paused/withdrawn** — affected operations disabled safely pending review.

A language translation or country selector does not make a country production-ready.

## 2. Country discovery dossier

For each target country, record:
- target customer segments and validated pain points;
- local business practices and buying process;
- official languages and terminology review owner;
- currency, payment methods, invoicing and tax questions;
- business identity and verification methods;
- applicable privacy, data protection, AI, consumer, competition, IP and sector requirements;
- data residency, cross-border transfer and retention constraints;
- local security and hosting expectations;
- commonly used ERP, CRM, accounting, identity and e-signature systems;
- potential integration partners and API access terms;
- support language, hours and escalation route;
- local legal counsel / accountable reviewer;
- evidence links, source dates and next review date.

## 3. First-market sequence

Initial commercial focus should follow actual signed demand, partner readiness and legal feasibility—not population size alone.

Suggested first wave:
1. United States — validate customer demand and state/federal scope for each intended use case.
2. France — use the existing Paris relationship as a design-partner opportunity, subject to confirmation.
3. One additional EU market — select based on an identified customer and integration partner.
4. Expand across the EU using shared regional controls plus each country's national requirements.
5. Add other regions only when customer demand, local review and support capacity exist.

The list is a prioritization proposal, not a claim that these markets are currently supported.

## 4. Country activation checklist

### Commercial
- [ ] At least one named design partner and documented use case.
- [ ] Buyer/supplier roles and willingness to pay validated.
- [ ] Local pricing, currency and contract terms reviewed.
- [ ] Support owner and escalation path assigned.

### Legal and privacy
- [ ] Local counsel or qualified compliance reviewer identified.
- [ ] Data categories, purposes, rights and retention mapped.
- [ ] Cross-border transfers and subprocessors reviewed.
- [ ] Required contracts, notices and assessments approved.
- [ ] Sector-specific restrictions assessed.

### Product and integration
- [ ] Locale and terminology reviewed by a competent speaker.
- [ ] Date, number, address, currency and time-zone behavior tested.
- [ ] Local connectors selected and permission-scoped.
- [ ] Import/export and error recovery tested.
- [ ] Accessibility and local document workflows checked.

### Security and operations
- [ ] Tenant isolation and authorization tests pass.
- [ ] Data residency and backup locations verified.
- [ ] Secrets, keys, logging and monitoring reviewed.
- [ ] Incident response and customer communication prepared.
- [ ] Restore and deletion tests completed.
- [ ] Rollback and country-pack revocation tested.

### Approval
- [ ] Product owner sign-off.
- [ ] Security/privacy sign-off.
- [ ] Legal/compliance sign-off.
- [ ] Operations/support sign-off.
- [ ] Versioned release record and next review date.

## 5. Pilot success metrics

Measure:
- time to onboard a local organization;
- percentage of workflows completed without manual re-entry;
- connector success and failure rates;
- data quality and provenance completeness;
- qualified data requests matched to licensed offers;
- request-to-contract and contract-to-delivery conversion;
- transaction time and dispute rate;
- customer retention and willingness to pay;
- support burden and cost to serve;
- policy exceptions and security incidents.

Do not use number of countries listed in a dropdown as a success metric.

## 6. Governance cadence

- Monthly: connector health, incidents, customer feedback and market pipeline.
- Quarterly: country-pack source review, legal change review and access review.
- On regulatory change: impact assessment before effective date where possible; emergency safe restriction if necessary.
- Annually: full country readiness re-approval and partner/support validation.

## 7. First practical milestone

For the first US, France and EU pilot candidates, complete a discovery dossier and map one end-to-end AI training-data transaction. Do not activate production transfers until rights, privacy, jurisdiction, security and contract checks are approved.
