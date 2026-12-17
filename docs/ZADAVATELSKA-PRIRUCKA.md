# GLOBALBROKERAI-WORLDCORE
## Zadavatelská příručka systému

**Verze dokumentu:** 1.0  
**Datum založení:** 17. 12. 2026  
**Repozitář:** `offliceglobalbrokerai-ops/GLOBALBROKERAI-WORLDCORE`  
**Stav dokumentu:** Pracovní základ – bude průběžně rozšiřován a ověřován.

---

## 0. Účel této příručky

Tato příručka je hlavním zadávacím, produktovým a technickým dokumentem projektu GLOBALBROKERAI-WORLDCORE (dále jen WORLDCORE).

Je určena:
- zadavateli a vlastníkovi projektu;
- programátorům a technickým dodavatelům;
- architektům a testerům;
- potenciálním obchodním a licenčním partnerům;
- osobám, které mají posoudit rozsah, náklady, rizika a připravenost systému.

Příručka popisuje, **co má systém dělat, proč to má dělat, jak má být navržen, jak se ověří jeho funkčnost a jak se bude posuzovat jeho cena a obchodní využití**.

Tento dokument není potvrzením, že všechny popsané funkce již existují. U každé oblasti se bude rozlišovat skutečný stav, požadovaný stav a budoucí návrh.

## 1. Pravidla pravdivého vykazování

Každá funkce a komponenta musí mít jeden z těchto stavů:

- **HOTOVO – OVĚŘENO:** implementace existuje a prošla popsaným testem.
- **IMPLEMENTOVÁNO – NEOVĚŘENO:** kód existuje, ale není doložen úspěšný test.
- **ROZPRACOVÁNO:** existuje pouze část implementace.
- **NAVRŽENO:** funkce je specifikována, ale není implementována.
- **BLOKOVÁNO:** realizace čeká na rozhodnutí, přístup nebo závislost.

Samotný popis, plán, odhad nebo zápis do GitHubu se nesmí vydávat za hotovou funkčnost.

## 2. Vize a hlavní cíl

WORLDCORE má být modulární softwarová platforma s centrálním řídicím jádrem Kernel. Má poskytovat společné mechanismy pro registraci, spouštění, správu, zabezpečení, komunikaci a kontrolu rozšiřitelných modulů.

Cílem je omezit opakované vytváření stejné infrastruktury v různých aplikacích a umožnit firmám stavět vlastní řešení na společném, kontrolovatelném základu.

### 2.1 Zásadní principy

1. Modularita – části mají jasně oddělené odpovědnosti.
2. Bezpečnost – oprávnění jsou explicitní a ověřovaná.
3. Rozšiřitelnost – nové moduly nesmí vyžadovat přepis celého jádra.
4. Auditovatelnost – důležité operace jsou dohledatelné.
5. Přenositelnost – systém má být použitelný v různých prostředích.
6. Ekonomická dostupnost – základní vývoj a provoz mají přednostně fungovat bez povinných placených AI API a cloudových služeb.
7. Ověřitelnost – každé důležité tvrzení o funkčnosti musí mít test nebo jiný důkaz.

## 3. Cíloví uživatelé a zákazníci

Možné cílové skupiny:
- softwarové společnosti;
- podnikové IT týmy;
- vývojáři modulárních aplikací;
- poskytovatelé AI služeb;
- integrační a technologické firmy;
- organizace potřebující řídit více interních nástrojů.

Konkrétní cílový segment, velikost trhu a ochota platit musí být ověřeny průzkumem a pilotními zákazníky. Nelze je považovat za prokázané pouze na základě technického návrhu.

## 4. Rozsah systému a hlavní komponenty

Následující seznam představuje architektonický rozsah, který se bude dále rozepisovat. Uvedení komponenty v seznamu samo o sobě nepotvrzuje její dokončení.

### 4.1 Kernel – centrální jádro

**Účel:** Zajišťovat společné řízení platformy a poskytovat stabilní rozhraní ostatním komponentám.

**Požadované funkce:**
- inicializace a řízené vypnutí;
- registrace komponent;
- evidence jejich stavu a verzí;
- správa životního cyklu;
- kontrola závislostí;
- ověřování oprávnění;
- předávání událostí;
- konfigurace;
- diagnostika a audit.

**Proč:** Bez společného jádra by jednotlivé moduly musely samostatně implementovat registraci, řízení, bezpečnost a provozní evidenci.

**Požadovaný výstup:** dokumentované API, stabilní rozhraní, testy životního cyklu, testy chybových stavů a provozní dokumentace.

### 4.2 Module Registry

**Účel:** Uchovávat přehled registrovaných modulů.

**Požadované funkce:** jednoznačná identita, název, verze, stav, metadata, závislosti a informace o oprávněních.

**Ověření:** registrace, aktualizace, odmítnutí duplicit, načtení záznamu a korektní chování při poškozených datech.

### 4.3 Capability Policy a Security Core

**Účel:** Rozhodovat, které operace smí konkrétní modul nebo uživatel provádět.

**Požadované funkce:** princip nejmenších oprávnění, explicitní pravidla, kontrola každého chráněného požadavku, bezpečné výchozí nastavení, audit zamítnutí a změn pravidel.

**Bezpečnostní požadavek:** Samotné oddělení modulů v kódu není bezpečnostní sandbox. Izolace procesů, souborového systému, sítě a systémových oprávnění musí být navržena a otestována samostatně.

### 4.4 Event Bus

**Účel:** Umožnit řízenou komunikaci mezi komponentami prostřednictvím událostí.

**Požadované funkce:** definované typy událostí, validace schémat, odběratelé, chybové stavy, logování a pravidla opakování.

**Ověření:** doručení, pořadí tam, kde je garantováno, chování při chybě odběratele a ochrana před nekontrolovaným opakováním.

### 4.5 Configuration Core

**Účel:** Spravovat konfigurační hodnoty a jejich validaci.

**Požadované funkce:** výchozí konfigurace, lokální konfigurace, validace, bezpečné zacházení s tajnými údaji a dokumentace proměnných.

### 4.6 Plugin Engine

**Účel:** Umožnit přidávání a správu rozšiřujících modulů.

**Požadované funkce:** manifesty, kompatibilita verzí, instalace, registrace, spuštění, zastavení, aktualizace, odebrání, závislosti, oprávnění a diagnostika.

**Bezpečnostní podmínka:** Plugin nesmí získat neomezený přístup k hostitelskému systému. Způsob izolace musí být součástí implementační specifikace.

### 4.7 Plugin SDK

**Účel:** Poskytnout vývojářům jednotný způsob tvorby kompatibilních pluginů.

**Požadované výstupy:** šablona pluginu, manifest, API, ukázkový plugin, validační nástroje, testovací prostředí a dokumentace.

### 4.8 AI Orchestrator

**Účel:** Koordinovat úlohy, které využívají AI modely nebo více specializovaných komponent.

**Požadované funkce:** příjem úkolu, rozdělení na kroky, výběr dostupného vykonavatele, předávání kontextu, kontrola výsledků, limity, časové limity a evidence nákladů.

**Provozní princip:** Lokální provoz prostřednictvím Ollama má být podporovanou možností. Externí placené modely mohou být volitelné adaptéry, nikoli povinná závislost základní instalace.

### 4.9 API Layer

**Účel:** Zpřístupnit funkce platformy dalším aplikacím a uživatelskému rozhraní.

**Zamýšlený základ:** FastAPI.

**Požadované funkce:** verzování API, autentizace, autorizace, validace vstupů, limity požadavků, chybové odpovědi a dokumentace.

### 4.10 Data Core

**Účel:** Zajistit ukládání a přístup k provozním a aplikačním datům.

**Základní varianta:** SQLite pro lehký lokální provoz.

**Rozšíření:** PostgreSQL jako volitelná varianta pro náročnější nebo víceuživatelská nasazení.

**Požadavky:** migrace schématu, zálohování, obnova, integrita dat, správa přístupu a dokumentace retence.

### 4.11 Audit a observabilita

**Účel:** Umožnit zjistit, co se v systému stalo, kdy, v jaké komponentě a s jakým výsledkem.

**Požadované funkce:** strukturované logy, identifikátory požadavků, auditní události, diagnostika, metriky a bezpečné zacházení s citlivými údaji.

### 4.12 PICO Analytics

**Účel:** Vyhodnocovat provozní data, využití modulů, výkon a chybovost.

Konkrétní metriky, dashboardy, výpočty a přínosy musí být samostatně specifikovány a ověřeny.

### 4.13 Frontend a administrační rozhraní

**Zamýšlený základ:** React a TypeScript.

**Požadované obrazovky:** přehled systému, moduly, stav služeb, konfigurace, oprávnění, události, audit, diagnostika a správa uživatelů.

### 4.14 IDE a vývojářské nástroje

**Účel:** Usnadnit tvorbu, kontrolu, testování a správu modulů.

Rozsah IDE, editoru, debuggeru a automatizace bude specifikován jako samostatný celek.

### 4.15 Android a Termux

**Účel:** Umožnit vývoj, instalaci nebo lokální provoz vybraných částí na mobilním zařízení.

Kompatibilita musí být ověřena podle konkrétního zařízení, verze Androidu, dostupné paměti a systémových omezení. Mobilní prostředí se nesmí automaticky považovat za náhradu produkčního serveru.

## 5. Technologické a provozní zásady

Výchozí zásady projektu:
- preferovat open-source a bezplatně dostupné komponenty;
- nevyžadovat placené AI API pro základní provoz;
- podporovat lokální běh;
- používat SQLite pro jednoduché instalace;
- PostgreSQL ponechat jako volitelné rozšíření;
- Ollama používat jako volitelnou lokální AI infrastrukturu;
- neaktivovat placené cloudové služby automaticky;
- jasně dokumentovat každou externí závislost.

## 6. Zadávání práce dodavateli

Každé zadání vývojáři musí obsahovat:

1. Název komponenty.
2. Účel a obchodní důvod.
3. Funkční požadavky.
4. Nefunkční požadavky.
5. Vstupy a výstupy.
6. Rozhraní a závislosti.
7. Bezpečnostní požadavky.
8. Chybové a hraniční stavy.
9. Testovací scénáře.
10. Akceptační kritéria.
11. Dokumentaci a předávané soubory.
12. Odhad pracnosti a nákladů.
13. Rizika a předpoklady.

Dodavatel nesmí označit část za dokončenou pouze proto, že vytvořil zdrojový kód. Musí dodat důkazy o testování a splnění akceptačních kritérií.

## 7. Testování a přejímka

Minimální testovací vrstvy:
- jednotkové testy;
- integrační testy;
- API testy;
- testy oprávnění;
- testy chybových stavů;
- testy obnovy dat;
- testy výkonu podle cílového nasazení;
- bezpečnostní testy;
- instalační a aktualizační testy.

Každý test musí mít identifikátor, popis, vstupní podmínky, postup, očekávaný výsledek, skutečný výsledek a stav.

## 8. Cena, náklady a obchodní hodnota

Cena systému se nesmí odvozovat pouze z počtu souborů, řádků kódu nebo rozsahu této příručky.

Budou se evidovat odděleně:
- skutečné náklady vývoje;
- odhad zbývající práce;
- reprodukční náklady;
- náklady provozu a podpory;
- náklady na bezpečnostní ověření;
- licenční model;
- potenciální tržní cena;
- doložené příjmy a uzavřené licence.

Každý peněžní odhad musí uvádět měnu, datum, předpoklady a metodu výpočtu. Neověřený obchodní potenciál nesmí být prezentován jako dosažená tržní hodnota.

## 9. Licenční a distribuční model

Možné budoucí varianty:
- bezplatná vývojová edice;
- komerční licence Kernelu;
- podniková licence;
- licence Plugin Engine;
- licence AI Orchestratoru;
- licence analytických komponent;
- placená podpora, údržba a integrace.

Před prodejem musí být vyřešena práva ke všem závislostem, licenční kompatibilita, podmínky distribuce, bezpečnostní odpovědnost a rozsah podpory.

## 10. Povinné výstupy projektu

Projekt musí postupně dodat:
- architektonický přehled;
- tuto zadavatelskou příručku;
- detailní specifikace komponent;
- zdrojový kód;
- instalační postup;
- konfiguraci a vzorové soubory;
- testy a výsledky testů;
- bezpečnostní dokumentaci;
- API dokumentaci;
- uživatelskou a administrátorskou příručku;
- licenční přehled;
- provozní a zálohovací postupy;
- seznam známých omezení.

## 11. Evidence změn

Každá významná změna musí obsahovat:
- datum;
- označení kapitoly;
- popis změny;
- důvod;
- dotčené komponenty;
- dopad na kompatibilitu;
- dopad na cenu a rizika;
- stav ověření.

## 12. Další rozpracování

Následující kapitoly budou doplněny postupně a samostatně:

1. Detailní specifikace Kernelu.
2. Detailní specifikace registru modulů.
3. Bezpečnostní model a sandbox.
4. Plugin Engine a SDK.
5. AI Orchestrator a správa modelů.
6. API a integrační standard.
7. Datový model a databázové migrace.
8. Audit, logování a monitoring.
9. PICO Analytics.
10. Frontend a administrační rozhraní.
11. IDE a vývojářské nástroje.
12. Android a Termux.
13. Instalace, aktualizace a nasazení.
14. Testovací a přejímací plán.
15. Licenční a obchodní model.
16. Cenový model a ekonomika provozu.
17. Bezpečnostní, právní a provozní rizika.

---

**Zásadní pravidlo:** Tato příručka je živý zadávací dokument. Každá nová kapitola musí být propojena s konkrétní komponentou, požadavkem, implementací a testem. Dokumentace musí vždy rozlišovat mezi tím, co je navrženo, co je naprogramováno a co bylo skutečně ověřeno.
