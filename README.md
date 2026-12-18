# GLOBALBROKERAI-WORLDCORE

Local-first platform core. The recommended commercial direction is a local Free Core with separately deployed hosted SaaS and enterprise self-hosted offerings.

## Important status

The current 0.4.0 package is an evaluation/self-hosted source package, **not a production SaaS service**. Production billing, signed customer licences, complete tenant isolation, full production identity lifecycle, and independently verified production operations are not yet established. Do not market proposed premium tiers as available.

## Architecture and rollout

- [Kernel technical architecture and module contracts](docs/WORLDCORE_X_KERNEL_TECHNICAL_ARCHITECTURE.md)
- [Česká verze technické architektury kernelu](docs/WORLDCORE_X_KERNEL_TECHNICAL_ARCHITECTURE_CS.md)
- [Master reference architecture](docs/WORLDCORE_X_MASTER_REFERENCE_ARCHITECTURE.md)
- [SaaS target architecture](docs/SAAS_TARGET_ARCHITECTURE.md)
- [SaaS implementation backlog and release gates](docs/SAAS_IMPLEMENTATION_BACKLOG.md)
- [Product packaging proposal](docs/PRODUCT_PACKAGING_PROPOSAL.md)
- [Global Country Intelligence architecture](docs/GLOBAL_COUNTRY_INTELLIGENCE_ARCHITECTURE.md)
- [Country Pack specification](docs/COUNTRY_PACK_SPECIFICATION.md)
- [Global interoperability and data sovereignty](docs/GLOBAL_INTEROPERABILITY_DATA_SOVEREIGNTY.md)
- [Country research and launch playbook](docs/COUNTRY_LAUNCH_PLAYBOOK.md)

## K0 source baseline

- [K0 — audit zdrojové základny a inventář dokumentačního repozitáře](docs/K0_SOURCE_BASELINE_AUDIT_CS.md)
- [K0 — nález samostatného runtime repozitáře](docs/K0_RUNTIME_REPOSITORY_DISCOVERY_CS.md)

## Product invariants

- Free Core must remain useful without a cloud account, billing provider or remote licence server.
- No silent fallback to paid external providers.
- No cross-tenant access; tenant context must be derived from authenticated server-side membership.
- Paid capabilities must be authorized server-side.
- Payment outages must not disable Free Core or block user data export.
- Plugin manifest validation is not an OS-level execution sandbox.

## Existing release evidence

See the evaluation package's docs/RELEASE_READINESS.md and docs/TECHNICAL_AUDIT_0.4.0.md for the tested scope and outstanding limitations.
