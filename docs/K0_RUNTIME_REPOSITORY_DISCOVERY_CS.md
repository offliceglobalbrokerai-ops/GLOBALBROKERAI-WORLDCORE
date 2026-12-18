# K0 — Nález kanonického runtime repozitáře

Datum kontroly: 2026-12-18
Stav: runtime nalezen v samostatném repozitáři; K0 je částečně odblokována, nikoli dokončena.

## 1. Oprava rozsahu předchozího auditu

Předchozí dokument `K0_SOURCE_BASELINE_AUDIT_CS.md` správně popisuje obsah repozitáře `offliceglobalbrokerai-ops/GLOBALBROKERAI-WORLDCORE` (bez koncového spojovníku). Tento repozitář je dokumentační a neobsahuje runtime.

Byl však nalezen druhý, samostatný repozitář:

- Kanonický kandidát runtime: https://github.com/offliceglobalbrokerai-ops/GLOBALBROKERAI-WORLDCORE-
- Výchozí větev: `main`
- Název obsahuje na konci spojovník (`WORLDCORE-`); nejde o stejný repozitář jako dokumentační `WORLDCORE`.

## 2. Potvrzený inventář runtime kandidáta

Rekurzivní Git tree byl načten přes GitHub API pro `main`.

- Tree SHA: `7c3ad50eb50f3db447efb765ef6db40b491481c5`
- `truncated=false`
- 155 položek stromu, z toho 141 souborů.
- 97 souborů Python celkem.
- 38 Python testovacích souborů.
- 22 dokumentačních souborů.
- 14 souborů frontendu.
- 1 workflow definice v `.github/workflows/ci.yml`.
- Přítomny jsou `worldcore/`, `tests/`, `frontend/`, `pyproject.toml`, `scripts/` a dokumentace.

V runtime stromu jsou mimo jiné balíčky/moduly `worldcore/kernel`, `worldcore/auth`, `worldcore/ai`, `worldcore/plugins`, `worldcore/pico`, dále `worldcore/app.py`, `database.py`, `organizations.py`, `organization_access.py`, `tenant_access.py`, `intelligence.py` a `intelligence_io.py`.

## 3. Historický commit a důkaz

Commit `48e9a453243258e3ba243938910f14e62ccfc95d` existuje v repozitáři `GLOBALBROKERAI-WORLDCORE-` (nikoli v dokumentačním repozitáři).

- Zpráva: `Record successful full CI verification`
- Datum: 2026-12-17T13:34:23Z
- Commit je nepodepsaný (`verification.verified=false`).
- Změna tohoto commitu upravuje pouze `docs/ROADMAP.md` a zaznamenává tvrzení o 130 úspěšných kontrolách GitHub Actions.

Tento commit je důkazem existence historického záznamu, nikoli sám o sobě nezávislým důkazem, že dnešní HEAD má stejný stav nebo že testy byly nyní znovu spuštěny.

## 4. Bezpečnost a testování

Při tomto auditu nebyly spuštěny GitHub Actions, workflow, buildy ani testy. Přítomnost `.github/workflows/ci.yml` se nesmí zaměnit za spuštění workflow.

Předchozí historický CI záznam neprokazuje aktuální testovací stav. Pro lokální ověření je třeba stáhnout přesně identifikovaný commit, zkontrolovat závislosti a spustit testy mimo GitHub Actions. Před testy se musí prověřit `pyproject.toml`, testovací konfigurace, skripty a bezpečnostní hranice.

## 5. Rozhodnutí K0

K0 je nyní **ČÁSTEČNĚ ODBLOKOVÁNA**: existuje konkrétní runtime kandidát a jeho úplný Git tree.

K0 není uzavřena, dokud nebude:

1. potvrzeno, že `GLOBALBROKERAI-WORLDCORE-` je autoritativní runtime repozitář pro projekt WORLD CORE X;
2. zkontrolována historie a případné další větve/tagy tohoto repozitáře;
3. zkontrolován dependency manifest a lockfile;
4. ověřen import graph, migrace, testy a bezpečnostní stav lokálně bez Actions;
5. porovnán runtime s oddělenými 0.4.0 ZIP moduly a určeny jejich verze a původ.

Do té doby se runtime nekopíruje do dokumentačního repozitáře a neslučují se moduly naslepo. Zachovává se GitHub Free a GitHub Actions se nespouštějí.
