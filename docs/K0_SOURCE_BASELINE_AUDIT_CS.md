# K0 — Audit zdrojové základny a inventář repozitáře

**Datum kontroly:** 2026-12-18  
**Větev:** `worldcore-development`  
**Rozsah:** Git tree repozitáře na této větvi; bez spuštění GitHub Actions.  
**Výsledek:** K0 není splněna. Aktuální větev obsahuje dokumentaci a JSON schémata, nikoli kanonický aplikační runtime.

## 1. Metoda a omezení

Byl načten rekurzivní Git tree pro větev `worldcore-development` přes GitHub API. Odpověď nebyla označena jako zkrácená (`truncated=false`). Kontrola potvrzuje obsah repozitáře v okamžiku auditu; nepotvrzuje obsah samostatných ZIP balíčků, lokálních pracovních adresářů ani jiných repozitářů.

Nebyly spuštěny GitHub Actions, workflow, buildy ani testy. Z tohoto důvodu tento audit neuvádí žádný výsledek testů.

## 2. Inventář potvrzených souborů

### Kořen
- `README.md`

### Dokumentace
- `docs/COUNTRY_LAUNCH_PLAYBOOK.md`
- `docs/COUNTRY_PACK_SPECIFICATION.md`
- `docs/GLOBAL_COUNTRY_INTELLIGENCE_ARCHITECTURE.md`
- `docs/GLOBAL_INTEROPERABILITY_DATA_SOVEREIGNTY.md`
- `docs/PRODUCT_PACKAGING_PROPOSAL.md`
- `docs/SAAS_IMPLEMENTATION_BACKLOG.md`
- `docs/SAAS_TARGET_ARCHITECTURE.md`
- `docs/WORLDCORE_X_KERNEL_TECHNICAL_ARCHITECTURE.md`
- `docs/WORLDCORE_X_KERNEL_TECHNICAL_ARCHITECTURE_CS.md`
- `docs/WORLDCORE_X_MASTER_REFERENCE_ARCHITECTURE.md`
- `docs/ZADAVATELSKA-PRIRUCKA.md`

### JSON schémata
- `schemas/country-pack.schema.json`
- `schemas/country-policy-rule.schema.json`

**Součet potvrzený v Git tree: 14 souborů — 1 README, 11 dokumentačních souborů a 2 JSON schémata.**

## 3. Co v tomto repozitáři nebylo nalezeno

V potvrzeném Git tree nejsou:
- Python aplikační balíček `worldcore/`;
- aplikační zdrojové soubory nebo runtime entrypoint;
- `pyproject.toml`, `requirements.txt`, `setup.cfg` nebo jiný potvrzený Python dependency manifest;
- adresář `tests/` ani pytest testy;
- databázové migrace;
- frontend aplikace a její package manifest;
- Dockerfile, compose deployment nebo Kubernetes manifests;
- CI workflow soubory v `.github/workflows/`;
- SBOM, lockfile nebo bezpečnostní scan report.

To znamená, že z tohoto repozitáře nyní nelze spustit ani ověřit runtime kernel, aplikační testy, frontend build nebo integrační běh. Neznamená to, že tyto soubory neexistují v samostatných ZIP balíčcích či jinde.

## 4. Stav modulů podle důkazů v repozitáři

| Oblast | Stav v tomto repozitáři | Důvod |
|---|---|---|
| Master architecture | Specifikováno | Architektonický dokument existuje |
| Kernel contracts | Specifikováno | Anglická a česká specifikace existují |
| Country pack | Specifikováno | Specifikace a JSON schema existují |
| Country policy | Částečně specifikováno | JSON schema existuje; runtime evaluator zde nebyl nalezen |
| Identity & Trust | Nedoloženo runtime kódem | V tomto Git tree není implementace |
| Compliance Intelligence | Nedoloženo runtime kódem | V tomto Git tree není implementace |
| Data Governance | Specifikováno na architektonické úrovni | Runtime modul zde nebyl nalezen |
| Data Exchange | Specifikováno na architektonické úrovni | Runtime modul zde nebyl nalezen |
| Connector Control Plane | Specifikováno na architektonické úrovni | Runtime modul zde nebyl nalezen |
| Connector Execution Plane | Specifikováno na architektonické úrovni | Runtime sandbox zde nebyl nalezen |
| Commercial / Billing | Specifikováno na architektonické úrovni | Runtime a payment integrace zde nebyly nalezeny |
| Audit runtime | Specifikováno na architektonické úrovni | Runtime úložiště auditu zde nebylo nalezeno |
| Frontend | Nedoloženo | Žádný frontend source tree ani package manifest |
| Test suite | Nedoloženo | Žádné testy ani test runner config |

„Nedoloženo“ znamená, že v kontrolovaném Git tree není důkaz. Nejde o tvrzení, že modul nemůže existovat v jiném artefaktu.

## 5. Důsledek pro další práci

Implementace K1 se nesmí začít naslepo v tomto dokumentačním repozitáři. Nejprve je nutné určit jeden kanonický runtime zdroj.

Požadovaný vstup:
1. autoritativní ZIP nebo větev obsahující runtime;
2. potvrzení, která verze je aktuální a která je pouze experimentální;
3. dependency manifest a lockfile, pokud existují;
4. původní test suite a instrukce pro lokální spuštění;
5. hash vstupního artefaktu, aby šlo prokázat, z čeho se vychází.

Po dodání runtime artefaktu se provede offline inventura, kontrola duplicitních modulů, import graph, migrací a testů. Až poté se rozhodne, které rozhraní kernelu implementovat a jaké změny jsou bezpečné.

## 6. Rozhodnutí K0

**K0 — NOT COMPLETE / BLOCKED**

Blokátor: kanonický runtime zdrojový strom není součástí aktuální větve `worldcore-development`.

Bezpečný další krok: dodat/určit autoritativní runtime ZIP nebo větev. Zachovat GitHub Free; nespouštět Actions. Nepřepisovat ani neslučovat samostatné moduly, dokud nebude ověřena jejich verze a původ.
