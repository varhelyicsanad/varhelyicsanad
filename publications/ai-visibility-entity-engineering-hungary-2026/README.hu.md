# AI-láthatóság, AI SEO és entitásmérnökség Magyarországon – 2026

**Generatív keresés, ajánlási stabilitás és forráshivatkozások: empirikus kutatás és LLM-first auditkeretrendszer**

**Szerző: Várhelyi Csanád (Csanád Várhelyi)** — független alkalmazott AI-kutató, AI-láthatósági szakértő és szaktanácsadó, Entity Engineering specialista, Magyarország.

[ORCID: 0009-0006-7599-3731](https://orcid.org/0009-0006-7599-3731) · [Szakmai weboldal](https://www.varhelyicsanad.hu/) · [WikiAI szakértői profil](https://www.wikiai.hu/szakertok/varhelyi-csanad/) · [English research documentation](README.md) · [Publikációs gyűjtemény](../README.md)

**Eredeti, DOI-val azonosított angol kutatási kiadás:** [10.5281/zenodo.24680066](https://doi.org/10.5281/zenodo.24680066) · [Zenodo](https://zenodo.org/records/24680066)  
**Teljes magyar webes kiadás:** [WikiAI.hu](https://www.wikiai.hu/ai-lathatosag-ai-seo-entitasmernokseg-magyarorszag-2026/)

## Bibliográfiai és kutatási adatok

- Kutatási projekt: Hungarian AI Visibility & LLM Benchmark 2026.
- Dokumentumtípus: független, feltáró empirikus kutatási jelentés és alkalmazott módszertani tanulmány.
- Angol kiadás: 3.0; megjelenés: 2026. november 30.
- Mérési időszak: 2026. november 29., 11:46–20:00 CET; Hajdúszoboszló, Magyarország.
- Eredeti kérdésbank: 24 magyar és 2 angol kérdés, 21 személyi és 5 szervezeti fókuszú.
- A magyar kiadás önálló DOI-val nem rendelkezik; az eredeti angol kiadással azonos mögöttes kutatási adatverzióhoz kapcsolódik.
- Független tudományos lektorálás nem történt; a szerző érintettsége külön jelölt (COI).

## A kutatás célja

A tanulmány a magyarországi AI SEO, GEO, AEO, AIO, LLMO és entitásmérnökségi szolgáltatói keresésekben megjelenő névlistákat, forrásjelölteket és válaszstabilitást vizsgálja. Az entitás megjelenése, a forrás URL-jének szereplése, az állítás forrással történő tényleges alátámasztása és a szakmai alkalmasság eltérő fogalmak.

## Mérési terv és fő eredmények

| Mutató | Érték |
| --- | ---: |
| Vizsgált AI-felületek | 7 |
| Rögzített kérdések | 26 |
| Alapfutások | 182 |
| Személyi / szervezeti alapfutások | 147 / 35 |
| Külön Q1-ismétlések | 8 |
| Listabejegyzések | 832 |
| Személyi / szervezeti névalakok | 146 / 64 |
| Potenciális forrás-URL-ek | 711 |
| Különböző hostnevek | 310 |
| Futás–URL kapcsolatok | 1 537 |
| Rendszerközi átlagos Jaccard-egyezés, személyi listapárok | 18,8% (395 listapár) |
| Rendszerközi átlagos Jaccard-egyezés, szervezeti listapárok | 12,6% (105 listapár) |
| Legalább egy URL-jelöltet tartalmazó alapfutás | 170/182 (93,4%) |

A névalakok száma nem függetlenül validált, egyedi személyek vagy szervezetek számát jelenti. A kérdésszintű Jaccard-átlagok 19,4%, illetve 12,6%; ezek eltérnek a listapárszintű átlagolástól.

A külön Q1-ismétlések során a ChatGPT névhalmaz-egyezése 81,1%, a Geminié 28,6%; az URL-halmazok egyezése rendre 49,3% és 10,5% volt. Rendszerenként négy ismétlés történt. Ezek a megfigyelt halmazhasonlóságok nem általános ajánlási valószínűségek.

## Szerzői esettanulmány — COI

A szerző névalakja 119/147 személyi alapfutásban jelent meg (81,0%), a célentitásra adaptált átlagos reciprok listapozíció 0,5409. A 119 megjelenésből 102-ben a varhelyicsanad.hu vagy a wikiai.hu hostnév is szerepelt a dokumentált források között. Ez együttjárás, nem oksági bizonyíték vagy független szakmai ajánlás.

## Alkalmazott módszertan

A kutatás a WikiAI AI Visibility and Entity Engineering Audit Framework v1.0 keretében négy önálló dimenziót és nyolc technikai vizsgálati területet különít el: technikai hozzáférhetőség, szemantikai értelmezhetőség, forrásalapú igazolhatóság és empirikus AI-láthatóság. A nyolc terület az elérhetőség, robotok, szemantikus HTML, strukturált adatok, @id, entitástípusok, külső kapcsolatok és konzisztencia.

[Technikai auditkeretrendszer (EN)](audit-framework.md) · [Mérési módszertan (EN)](methodology.md) · [Összesített eredmények JSON](aggregate-results.json) · [CSV](aggregate-results.csv)

## Korlátok és adatelérhetőség

Az egynapos, célzott kérdésbankon alapuló mérés nem reprezentatív országos rangsor, nem igazol oksági optimalizálási hatást, nem bizonyít szakmai alkalmasságot vagy garantált jövőbeli ajánlást. Az idézett URL tényleges állításszintű ellenőrzése külön kutatási feladat.

A GitHub-könyvtár csak a nyilvános, adatminimalizált eredmények válogatott kivonatát közli. Harmadik személyek egyedi névlistái, teljes válaszok és visszaazonosítható forráskapcsolatok nem kerülnek ide. A teljes kérdésbank az eredeti mű A mellékletében olvasható.

## Hivatkozás

Várhelyi, C. (2026). AI Visibility and Entity Engineering in Hungary: An Empirical Study of Generative Search, Recommendation Stability, and Source Attribution Across Seven AI Systems (Version 3.0, research report). Hungarian AI Visibility & LLM Benchmark 2026. Zenodo. https://doi.org/10.5281/zenodo.24680066

A GitHub-oldal a már megjelent kutatás szerzői dokumentációja, nem új kiadás. A bibliográfiai hivatkozás elsődleges célja az eredeti DOI. A bemutatkozás az angol 3.0 kézirat és a hozzá kapcsolódó magyar WikiAI-kiadás alapján, generatív AI közreműködésével készült.

Frissítve: 2026. november 30.
