# WORLD CORE X — Technická architektura kernelu a smlouvy modulů

**Stav:** cílová technická specifikace. Sama o sobě nedokládá implementaci ani integraci za běhu.  
**Nadřazený dokument:** `docs/WORLDCORE_X_MASTER_REFERENCE_ARCHITECTURE.md`  
**Kompatibilita:** lokální Free Core, volitelný hostovaný SaaS, podnikové vlastní nasazení.  
**Pravidlo:** tento dokument stanovuje hranice, rozhraní a akceptační podmínky. Netvrdí, že všechna popsaná rozhraní, služby a adaptéry již existují ve zdrojovém kódu.

> **Důležité pro technickou přesnost:** Identifikátory v kódu se nepřekládají. Názvy jako `principal_id`, `tenant_id`, `auth_strength`, `issued_at` a `expires_at` musí zůstat přesně v této podobě.

## 1. Odpovědnost kernelu

Kernel je malá a stabilní vrstva orchestrace a smluv mezi produktovými moduly. Zajišťuje:
- kanonický kontext požadavku a korelační metadata;
- registraci modulů a validaci jejich závislostí;
- konvence verzovaných obálek událostí;
- rozšiřovací body pro policy a autorizaci;
- koordinaci životního cyklu a hlášení stavu;
- zjišťování dostupných schopností bez automatického udělení oprávnění;
- deterministické smlouvy výsledků a chyb.

Kernel **nespravuje**:
- právní pravidla jednotlivých zemí;
- zákaznická obchodní data ani doménovou perzistenci;
- stav poskytovatelů plateb;
- přihlašovací údaje konektorů ani libovolné spouštění jejich kódu;
- autonomní právní rozhodování;
- vzdálenou licenční závislost pro Free Core.

Kernel musí zůstat malý. Obchodní logika patří do samostatných doménových modulů, nikoli do jedné centrální „všeřešící“ služby.

## 2. Směr závislostí

Povolený směr:

`API / UI adapters → Application use cases → Domain modules → Kernel contracts`

Infrastrukturní adaptéry implementují porty definované aplikačními nebo doménovými smlouvami:

`Infrastructure adapters → declared ports`

Kernel nesmí importovat konkrétní databázové ovladače, SDK platebních či cloudových služeb, UI frameworky ani moduly specifické pro jednotlivé země. Doménové moduly mohou používat stabilní smlouvy kernelu, ale nesmějí importovat soukromou perzistenci ani interní implementaci jiných doménových modulů.

Zakázané vzory:
- cyklické importy mezi doménovými moduly;
- přímé SQL dotazy do tabulek vlastněných jiným modulem;
- předávání surových HTTP request objektů do doménové logiky;
- důvěřování hodnotě tenant ID dodané klientem;
- mezimodulová volání obcházející publikované aplikační porty;
- spouštění konektorů přímo v procesu API.

## 3. Kanonické smlouvy

### 3.1 RequestContext

Povinná neměnná pole:
- `request_id`: jedinečný identifikátor požadavku;
- `correlation_id`: identifikátor pro trasování napříč službami;
- `principal_id`: ověřený aktér nebo explicitní systémový principal;
- `tenant_id`: tenant/organizace určená serverem; null je přípustné pouze pro výslovně veřejné nebo lokální systémové operace;
- `roles`: množina rolí určená serverem;
- `scopes`: udělené rozsahy akcí a zdrojů;
- `auth_strength`: úroveň jistoty autentizace;
- `issued_at` a `expires_at`: čas vydání a expirace;
- `source`: local, API, worker, scheduled nebo administrative;
- `policy_context_ref`: odkaz na vstupy/verzi policy, nikoli klientem ovládané přepsání pravidel.

Pravidla:
- konstruuje se až po autentizaci a ověření členství v tenantovi;
- po vytvoření je neměnný;
- nikdy se přímo nedeserializuje z nedůvěryhodného těla požadavku;
- workeři dostávají ověřenou obálku úlohy a kontext znovu sestaví/ověří;
- systémové identity jsou explicitní, mají minimální oprávnění a podléhají auditu.

### 3.2 Smlouva výsledku a chyby

Stabilní výsledek obsahuje:
- stav úspěchu nebo neúspěchu;
- strojově čitelný typovaný kód;
- bezpečnou zprávu pro uživatele;
- informaci, zda lze operaci opakovat;
- `correlation_id`;
- případné strukturované chyby jednotlivých polí.

Klientovi se nesmějí odhalovat stack traces, SQL, tajné hodnoty, interní cesty ani informace umožňující zjistit existenci dat jiného tenanta. Doménové chyby jsou typované; transportní adaptéry je mapují na HTTP nebo CLI odpovědi.

### 3.3 Module Manifest

Každý modul deklaruje:
- stabilní ID a sémantickou verzi;
- rozsah podporovaných verzí smluv/API;
- účel a vlastníka bounded contextu;
- povinné a volitelné závislosti;
- deklarované capabilities;
- požadované konfigurační klíče (pro tajné hodnoty pouze reference);
- vlastnictví databázového schématu a migrací;
- startup a health hooks;
- klasifikaci dat a deklarovaný odchozí síťový provoz;
- pravidla kompatibility a ukončování podpory.

Registrace ověřuje identifikátory, verze, graf závislostí a deklarované schopnosti. Registrace sama o sobě není autorizací a nepovoluje přístup do externí sítě.

### 3.4 EventEnvelope

Povinná pole:
- ID události a verze schématu;
- typ události;
- čas vzniku a čas zaznamenání;
- aktér/principal a tenant scope;
- `correlation_id` a `causation_id`;
- idempotency key, pokud je relevantní;
- identifikátor schématu payloadu;
- reference na původ dat a související policy rozhodnutí.

Události se pouze přidávají; historie se nepřepisuje. Opravy se zaznamenávají kompenzačními událostmi. Konzumenti musí být idempotentní a bezpečně odmítat nepodporované verze schématu.

## 4. Registr modulů a životní cyklus

Postup:
1. objevit metadata nainstalovaných modulů;
2. ověřit manifest a kompatibilitu;
3. vyřešit graf závislostí a detekovat cykly;
4. ověřit tvar konfigurace bez vypisování tajných hodnot;
5. spouštět migrace pouze prostřednictvím správce migrací;
6. inicializovat moduly v topologickém pořadí;
7. readiness zpřístupnit až po zprovoznění povinných závislostí;
8. moduly vypínat v opačném pořadí závislostí;
9. zaznamenávat přechody životního cyklu.

Selhání volitelného modulu nesmí zastavit nesouvisející funkce Free Core. Selhání povinné závislosti zabrání zpřístupnění závislé schopnosti. Registrace modulu nikdy nedokazuje jeho bezpečnost, právní schválení, licenci ani oprávnění.

## 5. Vlastnictví domén a porty

| Modul | Vlastní | Publikuje | Nesmí vlastnit |
|---|---|---|---|
| Identity & Trust | Identity, sessions, organizations, verification cases | Porty autentizace, identity a členství | Výklad právních předpisů zemí |
| Country Intelligence | Reference jurisdikcí, metadata country packů, vyhodnocení policy | Porty pro určení a vyhodnocení jurisdikce | Identitu uživatele a billing |
| Compliance Intelligence | Záznamy regulatorních zdrojů/změn a stav review | Evidence změn a dotazovací porty review | Právní poradenství a automatické potvrzení compliance |
| Data Governance | Metadata aktiv, klasifikaci, původ, účel a retenci | Governance a posouzení přenosu | Důkaz vlastnictví datasetu pouhým tvrzením |
| Data Exchange | Požadavky, nabídky, shody a licenční workflow | Aplikační API Exchange | Přímé spouštění konektorů |
| Connector Control Plane | Manifesty, souhlasy, scopes, reference konfigurace a stav | API správy konektorů | Spouštění libovolného kódu v procesu |
| Connector Execution Plane | Izolované úlohy a běhové prostředí adaptérů | Port pro spuštění úlohy a výsledek | Přímé rozhodování o tenant autorizaci |
| Commercial | Plány, subscriptions, entitlements a usage ledger | Porty nároků a měření spotřeby | Závislost startu Free Core |
| Audit | Append-only bezpečnostní a obchodní události | Port pro zápis a dotazování auditu | Ukládání tajných či nepotřebných payloadů |
| Kernel | Kontext, registr, smlouvy a životní cyklus | Sdílené stabilní smlouvy | Doménové tabulky a obchodní pravidla |

Modul smí přistupovat k jinému modulu pouze přes jeho publikovaný aplikační port nebo read model. Transakce napříč moduly používají explicitní orchestrace, outbox/inbox nebo kompenzační workflow, nikoli skryté zápisy do sdílených tabulek.

## 6. Základní aplikační toky

### 6.1 Operace ověřeného tenanta
1. API adapter ověří vstupní data.
2. Identity adapter autentizuje principal.
3. Resolver členství načte členství tenanta a role.
4. Context factory vytvoří neměnný `RequestContext`.
5. Application use case ověří scope požadované akce.
6. Příslušné policy porty vyhodnotí jurisdikční a governance omezení.
7. Doménový modul provede operaci přes vlastní repository interface.
8. Zapíše se auditní událost.
9. Adapter vrátí bezpečný výsledek.

### 6.2 Vysoce riziková datová transakce
1. Zaregistrovat metadata a reference původu.
2. Určit kontext vlastníka/controlleru, účel, zdroj a cíl.
3. Vyhodnotit klasifikaci dat a příslušné jurisdikce.
4. Shromáždit nezávislé review práv, soukromí a jurisdikce.
5. Vytvořit verzovaný záznam licence s výslovně povolenými účely.
6. Bezprostředně před předáním znovu vyhodnotit podmínky.
7. Samostatnou úlohu přenosu autorizovat pouze po splnění všech požadovaných kontrol.
8. Zaznamenat důkazy o doručení, expiraci přístupu a povinnosti po doručení.

Chybějící nebo zastaralé důkazy vedou k požadavku na review nebo k zamítnutí. Výchozí stav nikdy není tiché povolení.

### 6.3 Spuštění konektoru
1. Tenant admin vybere zkontrolovaný konektor.
2. Control Plane ověří identitu konektoru, použitelnost pro zemi/obor, scopes a souhlas.
3. Secret manager zpřístupní pouze pro danou úlohu omezenou secret reference.
4. Scheduler vydá krátkodobou ověřenou obálku úlohy.
5. Izolovaný worker vynucuje limity souborového systému, sítě, CPU, paměti a času.
6. Worker vrátí výsledek ověřený proti schématu a informace o původu.
7. Aplikační vrstva před uložením znovu ověří tenant/policy kontext.
8. Audit zaznamená spuštění, scopes, verzi, výsledek a stav odvolání.

### 6.4 Spuštění placené schopnosti
1. Autentizovat uživatele a určit tenanta.
2. Vyžádat entitlement pro konkrétní funkci a scope.
3. Entitlement service načte autoritativní serverový ledger.
4. Metering idempotentně rezervuje kvótu/rozpočet, je-li to potřeba.
5. Provést schopnost.
6. Zapsat usage event a vyrovnat rezervaci.
7. Při výpadku billing zachovat Free Core a export zákaznických dat; placená operace se řídí výslovnými pravidly pro výpadek/grace period.

## 7. Smlouvy perzistence

- Každý doménový modul vlastní své schéma, migrace a repository interfaces.
- Žádný jiný modul nezapisuje přímo do jeho tabulek.
- Každý řádek patřící tenantovi je omezen tenant ID; související cizí klíče zahrnují tenant scope.
- Repository metody vyžadují `RequestContext` nebo explicitní systémový scope; tenant ID nesmí být volitelný volně zadaný filtr.
- Lokální SQLite a hostované PostgreSQL musí splňovat stejnou behaviorální smlouvu.
- Databázově specifické chování je izolováno v adaptérech a pokryto contract testy.
- Audit, trust reviews, licence, entitlements a usage records používají append-only nebo kompenzační sémantiku.
- Migrace jsou seřazené, pokud možno vratné a testované z podporovaných předchozích verzí.
- Tajné hodnoty jsou mimo běžné doménové tabulky; ukládají se pouze neprůhledné secret references.

## 8. Smlouva autorizace

Autorizace je **deny by default** a vyhodnocuje:
- ověřeného principala;
- aktivní členství v tenantovi;
- role a resource scopes;
- vlastnictví zdroje a tenant scope;
- účel operace;
- sílu autentizace pro privilegované akce;
- příslušné policy a požadavky na důkazy;
- placený entitlement pouze tehdy, je-li daná funkce výslovně placená.

Viditelnost prvku v UI není bezpečnostní hranice. Background jobs znovu ověřují aktéra, tenanta, scope a policy před provedením vedlejších účinků. Administrativní break-glass přístup je oddělený, časově omezený, chráněný MFA a auditovaný.

## 9. Smlouva policy rozhodnutí

Odpověď policy decision obsahuje:
- výsledek: `allow`, `allow_with_conditions`, `require_evidence`, `require_human_review` nebo `deny`;
- stabilní reason codes;
- příslušná ID a verze policy;
- množinu jurisdikcí a reference důkazů pro jejich určení;
- podmínky a expiraci;
- reference reviewerů/schválení, pokud jsou relevantní;
- čas rozhodnutí a `correlation_id`.

Policy evaluator je deterministický pro stejné verzované vstupy. Neodvozuje právní pravidla z přirozeného jazyka a nepotvrzuje právní soulad. Neznámá, konfliktní, expirovaná nebo nerevidovaná pravidla nemohou povolit regulovanou či vysoce rizikovou operaci.

## 10. Hranice API a událostí

- Externí API adaptéry se verzují nezávisle na doménových modulech.
- OpenAPI a JSON Schema se generují/validují proti skutečným implementacím.
- Interní aplikační porty používají typované request/response smlouvy.
- Event schemas jsou verzovaná; breaking changes vyžadují novou major verzi nebo explicitní migrační strategii.
- Opakování používá idempotency keys; konzumenti vedou inbox/deduplication záznamy.
- Outbox záznamy se potvrzují atomicky se změnou domény, kterou oznamují.
- Veřejné API nikdy nevrací surový databázový model.

## 11. Konfigurace a tajné hodnoty

Priorita konfigurace je explicitní: bezpečné výchozí hodnoty → deployment config → tenant config, pokud je povolen. Tenant nesmí přepsat bezpečnostní invarianty platformy.

- Při startu ověřit konfiguraci a hlásit názvy klíčů, nikdy jejich tajné hodnoty.
- Tajné hodnoty jsou neprůhledné reference řešené z OS secret store nebo deployment secret manageru.
- Žádné secrets v Gitu, ZIP balíčcích, manifestech, auditních logách, error traces ani telemetrii.
- Lokální režim podporuje zákazníkem spravované secrets a nevyžaduje cloudový vault.
- Rotace a revokace secretu musí zneplatnit nebo nechat expirovat závislé konektorové relace.

## 12. Model selhání a degradace

- Lokální Free Core zůstává funkční při výpadku cloudu, billing, vzdálené identity, hostované telemetrie nebo externích AI providerů.
- Selhání volitelného konektoru deaktivuje pouze jeho schopnost.
- Selhání zdroje jurisdikčních/compliance důkazů blokuje pouze dotčené vysoce rizikové operace.
- Selhání zápisu auditu blokuje bezpečnostně citlivé vedlejší účinky, pokud je nelze bezpečně auditovat.
- Opakování fronty je omezené, používá backoff a dead-letter frontu s přehledem pro operátora.
- Externí volání mají explicitní timeout, circuit breaker a egress policy.
- Skryté opakování nesmí vytvářet duplicitní platby, licence, předání dat ani provize.

## 13. Požadované contract testy

| Oblast | Minimální akceptační testy |
|---|---|
| Kernel contracts | Validace manifestu, kompatibilita verzí, cykly závislostí, životní cyklus, typované chyby |
| Context & authorization | Odmítnutí podvrženého tenanta, revokace členství, kontroly rolí/scope, eskalace oprávnění |
| Persistence | Parita SQLite/PostgreSQL, upgrade migrací, tenant-scoped foreign keys |
| Events | Kompatibilita schémat, duplicitní doručení, atomicita outboxu, předpoklady řazení |
| Policy | Determinismus, priorita deny, zastaralá/neznámá policy, požadavky na důkazy a review |
| Data Governance | Nesoulad účelu, chybějící práva, retence, mazání, zamítnutí přenosu |
| Data Exchange | Izolace tenantů, nezávislé review, oddělení doručení od schválení licence |
| Connectors | Minimalizace scope, souhlas, zákaz egress, pokusy o únik ze sandboxu, timeout/resource limity |
| Commercial | Odmítnutí podvrženého platebního redirectu, podpis webhooku, idempotence, revokace entitlementu |
| Resilience | Výpadek provideru, retry fronty, selhání auditu, obnova zálohy, export při výpadku billing |

## 14. Definice dokončení specifikace kernelu

Architektura je specifikována, když:
- [ ] Každý modul má jednoho vlastníka bounded contextu a publikovaný port.
- [ ] Graf závislostí je acyklický a vynucovaný lokálními testy/CI.
- [ ] `RequestContext` je neměnný a odvozený serverem.
- [ ] Smlouvy událostí, chyb, manifestů a policy rozhodnutí jsou verzované.
- [ ] Doménová perzistence je izolována za repository interfaces vlastněnými moduly.
- [ ] Tenant scope je povinný na každé datové cestě patřící tenantovi.
- [ ] Connector Control Plane a Execution Plane jsou oddělené.
- [ ] Placené entitlements jsou oddělené od autentizace a Free Core.
- [ ] Chování při selhání je explicitní a zachovává lokální Free Core.
- [ ] Pro každý publikovaný port existují contract testy.
- [ ] Capability matrix mapuje každou smlouvu na implementovaný/testovaný kód a důkazy.

## 15. Postup implementace

**K0 — Source baseline:** určit kanonický zdrojový strom runtime, verze balíčků, stav migrací, inventář závislostí a testovací příkazy.

**K1 — Kernel contracts:** implementovat `RequestContext`, typované výsledky/chyby, manifest modulů, registry a validaci grafu závislostí.

**K2 — Persistence and audit ports:** definovat repository interfaces, migrace, append-only audit contract a SQLite contract testy.

**K3 — Identity and tenant context:** odvozovat kontext z ověřeného členství a vynucovat jej na hranicích API i repository.

**K4 — Policy and jurisdiction ports:** propojit country resolver a policy evaluator přes stabilní rozhraní; u nevyřešených vysoce rizikových operací postupovat fail-closed.

**K5 — Domain integration:** propojit Data Governance, Data Exchange, Compliance a Trust přes publikované porty a event contracts.

**K6 — Connector isolation:** vytvořit samostatnou hranici pro worker execution; samotná validace manifestu nestačí.

**K7 — Commercial boundary:** doplnit entitlement, metering a billing adaptéry, aniž by na nich závisel Free Core.

**K8 — Production gates:** frontend build, dependency/SBOM/security kontroly, cross-tenant testy, backup/restore, load a failure testy a nezávislé posouzení.

K0 se nesmí přeskočit. Pozdější etapa se nesmí označit za dokončenou pouze proto, že existuje její návrhový dokument.

## 16. Současný stav a důkazní disciplína

Tento dokument je technickou smlouvou cílového systému. **Nedokazuje**, že:
- je v tomto repozitáři přítomen kanonický runtime zdrojový strom;
- jsou popsaná rozhraní implementována;
- jsou samostatně připravené moduly integrovány;
- všechny testy procházejí jako jedna kompletní sada;
- SaaS tenant isolation, billing, connector sandboxing nebo produkční provoz jsou připravené.

Pro každé vydání udržujte evidence matrix se stavy:
- **implemented and tested** — implementováno a otestováno;
- **implemented but incompletely tested** — implementováno, ale neúplně otestováno;
- **specified only** — pouze specifikováno;
- **not implemented** — neimplementováno;
- **externally dependent** — závislé na externím systému.

Každé tvrzení propojte s commitem, testovacím příkazem/výstupem a hashem artefaktu.

**Následující architektonická brána: K0 — kanonický zdrojový kód a inventář modulů.**
