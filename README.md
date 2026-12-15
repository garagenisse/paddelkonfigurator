# Paddelkonfigurator (grönlandspaddel)

Ett verktyg för att planera och såga en grönlandspaddel. Man matar in måtten, och verktyget räknar ut en **sågtabell** (hur djupt man sågar in från råämnet vid varje station), ritar en 1:1-mall, visar paddeln i 3D och kan exportera en STL-fil för CNC.

Allt körs i webbläsaren. Det finns inget bygge, ingen server och inga beroenden. Öppna HTML-filen med dubbelklick (`file://`) eller lägg den på valfri statisk webbhost. Den enda externa kopplingen är anonym besöksstatistik, som bara körs på den publicerade sidan (se [Besöksstatistik](#besöksstatistik)).

> **Nuvarande version: [`prototype/paddelkonfigurator-v11.html`](prototype/paddelkonfigurator-v11.html).**
> De äldre filerna (v1–v10) ligger kvar som historik. Se [Versioner](#versioner).

## Innehåll

- [Snabbstart](#snabbstart)
- [Filstruktur och versioner](#filstruktur-och-versioner)
- [Koordinater och enheter](#koordinater-och-enheter)
- [Geometrimodellen](#geometrimodellen)
- [Stationer och sågtabellen](#stationer-och-sågtabellen)
- [Beräknade värden](#beräknade-värden)
- [Programflöde](#programflöde)
- [Kontroll av orimliga mått](#kontroll-av-orimliga-mått)
- [3D-vyn](#3d-vyn)
- [Export](#export)
- [Spara och ladda konfiguration](#spara-och-ladda-konfiguration)
- [Hjälpsystemet](#hjälpsystemet)
- [Säkerhet och publicering](#säkerhet-och-publicering) (inkl. GitHub Pages)
- [Kända begränsningar](#kända-begränsningar)
- [Så gör du vanliga ändringar](#så-gör-du-vanliga-ändringar)
- [Testa](#testa)
- [Idéer för fortsatt arbete](#idéer-för-fortsatt-arbete)

## Snabbstart

1. Öppna `prototype/paddelkonfigurator-v11.html` i en modern webbläsare (Chrome, Edge, Firefox, Safari).
2. Ändra måtten i vänsterpanelen. Allt uppdateras direkt.
3. Håll muspekaren över ett fält (eller tryck på **i**) för en förklaring med minibild.

Det finns inget att installera. För att publicera räcker det att lägga filen på en statisk host (se [Säkerhet och publicering](#säkerhet-och-publicering)).

## Filstruktur och versioner

```
padelkonfigurator/
├── README.md
├── .github/workflows/pages.yml      ← publicerar senaste versionen på GitHub Pages
└── prototype/
    ├── paddelkonfigurator-v1.html   ← tidiga prototyper
    ├── …
    ├── paddelkonfigurator-v7.html   ← geometri, 3D, STL, sågstopp (grunden)
    ├── paddelkonfigurator-v8.html   ← + spara/ladda konfiguration
    ├── paddelkonfigurator-v9.html   ← + kontroll av orimliga mått
    ├── paddelkonfigurator-v10.html  ← + hjälp, guide, 3D-fokus, fullskärm, sidfot, CSP
    └── paddelkonfigurator-v11.html  ← + svenska/engelska (språkväljare)
```

Varje version är **en enda fristående HTML-fil** (CSS och JavaScript inbäddade). En ny version har skapats genom att kopiera föregående fil och bygga vidare, och varje version har en egen commit i git.

### Versioner

| Version | Nytt |
|---|---|
| v1–v6 | Tidiga prototyper. |
| v7 | Parametrar, geometrimodell, sågtabell, 2D-ritning (SVG), interaktiv 3D, STL-export. |
| v8 | Spara/ladda konfiguration som JSON. |
| v9 | Validering av orimliga mått (negativa sågdjup m.m.) med visuell markering. |
| v10 | Hjälpkort med minibilder, guide och ordlista, 3D-fokus/panorering/fullskärm, sidfot, CSP och härdning. |
| v11 | Språkstöd: svenska och engelska (språkväljare, standard efter webbläsarens språk). Hjälp, guide och gränssnitt är översatta. |

> Versionsnumret står hårdkodat på tre ställen i v11: `<title>`, `<h1>` och sidfoten. Uppdatera alla när du skapar en ny version.

## Koordinater och enheter

- Alla mått är i **millimeter** (undantag: kantvinkel i grader, densitet i kg/m³).
- Paddeln är symmetrisk kring mitten. Modellen beräknas från **mittlinjen (x = 0)** ut mot spetsen, och `getGeometryAt` använder `|x|`.
- **x** = längs paddeln, **y** = bredd (fram–bak), **z** = tjocklek (upp–ner). Samma axlar används i STL-exporten.
- Måtten på stationerna är avstånd från mitten (0) ut mot en spets.

```
        skaft (loom)   skuldra          blad               spets
  x=0 ├───────────────┼───────┼───────────────────────────┤ x=totalL/2
      0          loomL/2   loomL/2+shoulderL
```

## Geometrimodellen

Kärnan är `getGeometryAt(x, p)`, som för en position `x` returnerar tvärsnittet: bredd `w`, tjocklek `t`, ryggåsens bredd `ridgeW`, kanttjocklek `edgeT`, sågdjup och fasmått. Allt annat (tabell, ritning, 3D, STL, area, vikt) bygger på den funktionen.

Paddeln delas i tre zoner längs `|x|`:

| Zon | Intervall | Bredd `w` | Tjocklek `t` |
|---|---|---|---|
| Skaft | `0 … loomL/2` | `loomW` | `loomT` |
| Skuldra | `loomL/2 … loomL/2 + shoulderL` | jämn övergång (smoothstep) `loomW → rootW` | jämn övergång `loomT → rootT` |
| Blad | `… totalL/2` | linjär `rootW → bladeW` (taper) | linjär `rootT → tipT` |

- **Skuldra:** utnyttjar `smoothstep` så att övergången blir mjuk. Är `shoulderL = 0` finns ingen skuldra, och måtten **stegar tvärt** där bladet börjar (en varning visas om `loomW/loomT` skiljer sig från `rootW/rootT`).
- **Spetsavrundning:** inom `tipR` från spetsen minskas bredden med en cirkelbåge (`w -= 2·(tipR − √(tipR² − dy²))`) och begränsas nedåt till 8 mm. Avrundningen tillämpas bara i bladzonen.
- **Ryggås** (`ridgeW`): den plana ytan på mitten av 8-kantsprofilen. Den går från `0,45·loomW` i skaftet till `ridgeRoot` vid rot och `ridgeTip` vid spets.
- **Kant** (`edgeT`): `0,45·loomT` i skaftet, därefter `min(t, edgeT)`.
- **Tvärsnittet** är en 8-kant (ryggås upp och ner, fas, kant). `bevelTopInset = (w − ridgeW)/2` och `bevelEdgeDrop = (t − edgeT)/2`.

### Rå och avklippta värden

`getGeometryAt` returnerar **både** avklippta värden (`sawDepthW`, `sawDepthT`, `bevelTopInset`, `bevelEdgeDrop`, minst 0) och orensade (`rawSawW`, `rawSawT`, `rawTopInset`, `rawEdgeDrop`). Beräkningar använder de avklippta, men tabellen och valideringen använder de **orensade** så att orimliga mått (minus) syns i stället för att döljas. Gör inte om det till `Math.max(0, …)` i tabellen.

## Stationer och sågtabellen

`getDynamicStations(p)` bygger listan över stationer:

- **Brytpunkter** (gulmarkerade): Centrum, Skuldra start, Skuldra slut/Bladrot, Spetsavrundning start, Bladspets.
- **Mellansteg** var `stationStep` mm i skaftet och längs bladet.
- **Delsnitt** (`subDivisions`) i skuldran och spetsavrundningen, där formen ändras snabbt.
- Loopar begränsas till `totalL/2` så att orimliga värden inte kan ge oändligt många varv.

Sågtabellen visar för varje station:

| Kolumn | Betydelse |
|---|---|
| Bredd (W) / Tjocklek (T) | Färdigt mått vid stationen. |
| Sågstopp bredd | `(blankW − w)/2`, djup från råämnets fram- och baksida. |
| Sågstopp tjocklek | `(blankT − t)/2`, djup från över- och undersidan. |
| Fas ovansida (in) | Hur långt in från sidan fasen börjar på ovansidan. |
| Fas kant (ned) | Hur långt ner på kanten fasen slutar. |

## Beräknade värden

`calculateMetrics(p)` integrerar numeriskt med 2 mm steg över halva paddeln:

- **Volym:** tvärsnittsarea × dx, där area = `w·t − 4·½·bevelTopInset·bevelEdgeDrop` (rektangel minus fyra hörntrianglar). Hela volymen = 2 × halva.
- **Vikt:** `volym × densitet`.
- **Bladyta under vatten** (ett blad): `∫ w dx` över de sista `submergedL` mm.
- **Effektiv bladyta:** bladytan × `cos(cantAngle)`.
- **Bladlängd** och **taper** (`(bladeW − rootW)/bladeLen` i mm per meter).

Beräkningarna är ingenjörsmässiga uppskattningar, inte hydrodynamisk simulering.

## Programflöde

All logik ligger i ett `<script>`-block i varje fil.

```
input/select ändras ──► updateAll()
                          ├─ getParams()        läser alla fält till ett objekt p
                          ├─ validate(p)        ger {issues, fatal, hasError}
                          ├─ renderIssues()     meddelanderader, fältmarkering, sektionsbadge
                          ├─ viewBlocked        true vid fel: 3D döljs, export spärras
                          ├─ calculateMetrics() (endast om inga fel)
                          ├─ generateSVGString()  2D-ritning
                          ├─ render3D()           3D (endast om inga fel)
                          └─ tabellen            getDynamicStations + getGeometryAt
```

Nyckelfunktioner:

| Område | Funktioner |
|---|---|
| Indata | `getParams`, `numOr` |
| Geometri | `smoothstep`, `getGeometryAt`, `getDynamicStations`, `calculateMetrics` |
| 2D | `generateSVGString` (konstanter i `SVG_LAYOUT`) |
| 3D | `render3D`, `project3D`, `getOctagonRing`, `animateCam`, `focusPart`, `setCam` |
| Export | `downloadSTL`, `downloadSVG`, `getSmoothRing`, `addTriangle` |
| Konfiguration | `saveConfig`, `parseConfig`, `applyConfigValues`, `CONFIG_FIELDS` |
| Validering | `validate`, `renderIssues`, `stationIsBad` |
| Hjälp | `HELP`, `DRAWING_HL`, `miniPic` (+ `picPlan` m.fl.), `initHelp`, `updateHelp` |

`getParams` läser alltid det **riktiga** inmatade värdet, även 0 och negativa tal (`numOr`). Bara tomma eller ogiltiga fält faller tillbaka på standardvärdet, och det flaggas som en varning.

## Kontroll av orimliga mått

`validate(p)` är en ren funktion utan sidoeffekter (förutom att läsa fälten för tomma värden). Den returnerar `{ issues, fatal, hasError }`, där varje `issue` är `{ level: 'error' | 'warn', fields: [fält-id], msg, fix? }`.

- **Fel (rött):** geometrin går inte att såga eller bygga. Exempel: råämnet för litet (negativt sågdjup), ryggås bredare än bladet, spetsradie för stor, inget blad kvar, mått ≤ 0 eller negativa.
- **Varning (gult):** går att räkna men ser konstigt ut. Exempel: skulderlöst steg, bladet smalare/tjockare mot spetsen, mycket tunn spets, ovanlig densitet, tomma fält.
- **`fatal`:** totallängd ≤ 0 eller > 6000 mm, eller stationsavstånd < 5 mm. Då ritas varken ritning eller tabell, eftersom loopar annars kunde hänga sig.
- Vid `hasError` döljs 3D (platshållare), statistiken visar `–` och SVG/STL-knapparna spärras (`viewBlocked`). **Spara/ladda fungerar alltid.**
- Valideringen kontrollerar hela paddeln genom att sampla `getGeometryAt` var 2:a mm (`maxW`, `maxT`, ryggås mot bredd).
- `EPS = 0,05` mm: värden under −0,05 räknas som orimliga (så att det som visas som `-0.0` inte flaggas).

Tröskelvärden (6000 mm, 5 mm, 150–1200 kg/m³, 3 mm tunn spets, 8 mm min. spetsbredd) är valda pragmatiskt och kan justeras i `validate`.

## 3D-vyn

En egen enkel renderare på 2D-canvas, utan bibliotek. Paddeln delas i 90 skivor som var och en är en 8-kantig ring (`getOctagonRing`). Sidoytorna ritas som fyrhörningar sorterade bakifrån och fram (**painter's algorithm**), med fast ljussättning per sida och blåtonat under vattenlinjen.

- **Kamera:** `camYaw`, `camPitch`, `camZoom` (0,4–40×), `camTargetX` (vilken punkt längs paddeln som ligger i mitten) och `camPanX/camPanY` (flytt i bildpunkter).
- **Styrning:** dra = rotera; skift/höger/mitt-klick + dra = flytta; scroll = zooma mot pekaren; dubbelklick = fokusera på punkten (`lastQuads` används för träfftest); fokusknappar (`focusPart`: Hela, Skaft, Skuldra, Blad, Spets).
- **Övergångar** med `animateCam` (log-interpolerad zoom, avbryts av musen).
- **Fullskärm:** riktig Fullscreen API om möjligt, annars täcker vyn fönstret med CSS. Canvasen får då skärmens pixelstorlek (`resizeCanvas3D`).
- **Begränsningar:** painter's algorithm ger små sorteringsfel vid vissa vinklar och ingen skuggning mellan ytor. Det finns inget pekskärmsstöd (nyp/dra med finger).

## Export

- **SVG-mall:** `downloadSVG` ger en 1:1-ritning (halv paddel) i mm med råämnesram, stationslinjer, ryggås- och kantfaslinjer, vattenlinje och en **skaltest** (100 × 50 mm att mäta före sågning). Skriv ut med skalan 100 %.
- **STL:** `downloadSTL` ger hela paddeln (ASCII-STL, mm) med 4 mm längsupplösning. Två profiler:
  - *Färdigrundad:* 36-punkters superellips (exponent 0,9) med bredd `w` och tjocklek `t`.
  - *8-kantig:* samma 8-kant som i ritningen.
- Båda exporterna är **spärrade vid fel**, och `revokeObjectURL` anropas efter nedladdning.

## Spara och ladda konfiguration

Konfigurationen sparas som en liten JSON-fil med bara indata (inga kamerapositioner eller beräknade värden):

```json
{
  "format": "paddelkonfigurator",
  "formatVersion": 1,
  "params": {
    "blankT": 36, "blankW": 88, "totalL": 2200, "loomL": 500, "shoulderL": 60,
    "loomW": 34, "rootW": 56, "bladeW": 84, "tipR": 25,
    "loomT": 28, "rootT": 16, "tipT": 6, "edgeT": 3.5,
    "ridgeRoot": 12, "ridgeTip": 4,
    "woodPreset": "370", "density": 370,
    "submergedL": 650, "cantAngle": 15,
    "step": 100, "subDiv": 2, "stlProfile": "smooth"
  }
}
```

- **Fältlistan** är `CONFIG_FIELDS` (nyckel i filen → fältets `id`). Den är enda sanningskällan för både spara och ladda.
- **Laddning är strikt:** `parseConfig` validerar hela filen innan något ändras. Okända nycklar ignoreras, tal måste vara ändliga och väljare måste matcha ett giltigt `<option>`. Strängar från filen når aldrig HTML. En trasig fil ger ett felmeddelande och lämnar formuläret orört.
- **Saknade fält** återgår till standardvärdet (`defaultValue`/`defaultSelected`).
- **Nyare filer** (`formatVersion` större än kodens) avvisas. Höj `CONFIG_FORMAT_VERSION` vid ändringar som inte är bakåtkompatibla.
- Nedladdning sker via Blob + `<a download>` och laddning via `<input type="file">` + `FileReader`, så det fungerar över `file://`.

## Hjälpsystemet

- **`HELP`:** förklaringstexter per fält-id (och `th:…` för tabellrubriker): titel, text, minibild (`pic` + `hl`) och ev. enhet (`unit`).
- **Minibilder:** fem schematiska grundbilder (`picPlan`, `picSide`, `picSection`, `picCant`, `picStations`) som genererar inline-SVG. De är **överdrivna och inte i skala**. Varje parameter markerar sin del i orange med en pil.
- **Kort:** ett enda flytande element (`#helpCard`) som `updateHelp` fyller och placerar. Triggers är hover, tangentbordsfokus, eller tryck på **i** (fäster kortet). Fokuskort försvinner efter `HELP_FOCUS_MS` (4 s) eller när man skriver, hover-kortet försvinner direkt.
- **Skuggning i ritningen:** `DRAWING_HL` ger zoner i mm för en parameter, och `applyDrawingHighlight` lägger ett `<g id="hlLayer">` ovanpå förhandsvisningen (påverkar inte exporten).
- **Guide:** `<details id="guide">` med figurer (återanvänder `picPlan('zones')` och `picSection('labels')`), tabellläsning och ordlista.
- ⓘ-knapparna sätts in av `initHelp` vid start (de finns inte i HTML-källan).

## Säkerhet och publicering

Appen är klientbaserad och har ingen backend. En säkerhetsgranskning av v10 hittade **inga utnyttjningsbara sårbarheter**.

- Alla `innerHTML`/mallsträngar får bara siffror (via `parseFloat` och `Number.isFinite`) eller konstanter. Indata från importerade filer sätts med `.value`/`textContent`. **Behåll den regeln:** lägg aldrig filinnehåll eller fri text i `innerHTML`.
- **CSP via `<meta>`:** `default-src 'none'; script-src 'unsafe-inline' https://gc.zgo.at; style-src 'unsafe-inline'; img-src data: blob:; connect-src https://garagenisse.goatcounter.com/count; object-src 'none'; base-uri 'none'; form-action 'none'`. Den blockerar allt externt utom besöksstatistiken (se [Besöksstatistik](#besöksstatistik)), samt formulär och inbäddade objekt. `unsafe-inline` behövs eftersom skriptet och ca 25 `onclick`-hanterare är inline. Vill du ha en strikt policy: flytta hanterarna till `addEventListener` och använd en hash i `script-src`.
- `referrer` är satt till `no-referrer`.
- **Via HTTP-headers på hosten** (går inte i meta-tagg): `frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, `Strict-Transport-Security`. GitHub Pages kan inte sätta egna headers, men Netlify, Cloudflare Pages, Vercel och nginx kan. Kör alltid **HTTPS**.
- Överbelastning begränsas av valideringen (längd ≤ 6000 mm, stationsavstånd ≥ 5 mm), så loopar och STL-storlek är begränsade.

### Publicering på GitHub Pages

Arbetsflödet [`.github/workflows/pages.yml`](.github/workflows/pages.yml) publicerar vid varje push till `main`:

- Det väljer den **högsta** `prototype/paddelkonfigurator-vN.html` (`sort -V`) och kopierar den till `_site/index.html`. Det finns alltså ingen dubblerad fil i repot, och en ny version publiceras automatiskt när den pushas.
- **Äldre versioner (v1–v10) publiceras inte**, så sidan har bara den version som har CSP och härdning.
- **Engångsinställning:** i repots *Settings → Pages* ska *Source* vara **GitHub Actions**. Därefter bygger och publicerar arbetsflödet av sig självt (se fliken *Actions*).
- Adressen blir `https://<användare>.github.io/<repo>/`. Allt i appen använder relativa sökvägar och inga externa resurser (förutom statistiken), så den fungerar under en undersökväg.
- GitHub Pages kan inte sätta egna HTTP-headers (se ovan), så bara meta-CSP:n gäller.

### Besöksstatistik

Den publicerade sidan använder [GoatCounter](https://www.goatcounter.com) för anonym statistik (inga cookies, inga personuppgifter). Dashboarden finns på `https://garagenisse.goatcounter.com`.

- **Bara på `https:`.** Ett litet skript först i `<script>`-blocket laddar `https://gc.zgo.at/count.js` endast om `location.protocol === 'https:'`. Vid lokal körning (`file://`) eller `http://localhost` laddas inget och inga anrop görs, så egna tester räknas inte.
- **Händelser:** `trackEvent(namn)` skickar bara ett händelsenamn: `export-stl`, `export-svg`, `save-config`, `load-config`. **Inga mått eller konfigurationer skickas.** Funktionen gör ingenting om statistiken inte är laddad (t.ex. vid annonsblockerare) och kan inte störa appen.
- **CSP:** de enda externa undantagen är `script-src https://gc.zgo.at` och `connect-src https://garagenisse.goatcounter.com/count`.
- **Sidfoten** informerar besökarna om statistiken. Ändras detta (annan tjänst eller mer data) måste sidfotens text och denna README uppdateras.
- **Egna besök:** stäng av dina egna besök i GoatCounters inställningar, annars räknas de på den publicerade sidan.
- **Byta eller ta bort statistiken:** ta bort startskriptet, `trackEvent` och dess anrop, och återställ `connect-src 'none'` och `script-src 'unsafe-inline'` i CSP:n.

## Kända begränsningar

- **Modellen är förenklad.** Bredd och tjocklek följer linjära eller släta kurvor. Det finns ingen hydrodynamik, ingen böjstyvhet och ingen hållfasthetsberäkning.
- **Färdigrundad STL ignorerar ryggås och kantfas.** Den använder en superellips med bredd och tjocklek. Använd 8-kantsprofilen för att få fasningarna med.
- **Ryggåsen minskas inte av spetsavrundningen** medan bredden gör det. Nära spetsen kan ryggåsen därför bli bredare än bladet (fångas av valideringen).
- **Spetsavrundningen tillämpas bara i bladzonen.** Är `tipR` längre än bladet är det ett fel.
- **Skuldra = 0** ger ett tvärt steg, inte en mjuk övergång.
- **Bladytan** för ett blad räknas som projicerad bredd × längd, utan hänsyn till sidoprofilen.
- **3D:** painter's algorithm (små sorteringsfel), inget pekskärmsstöd, och bara mus och tangentbord för hjälp.
- **Endast svenska.** Texterna ligger inbäddade i koden.
- **Inga automatiska tester.** Se [Testa](#testa).
- **Hjälptexterna är författarens förklaringar** och bör granskas av någon som bygger paddlar, särskilt termerna skuldra, ryggås, fas och kant (de kan variera mellan byggare).
- **Versionsnumret** är hårdkodat på tre ställen (se ovan).

## Så gör du vanliga ändringar

### Ny parameter

1. **HTML:** lägg till ett fält med `id` i rätt `<details>`-sektion (`<div class="form-group">` med `<label>` + `<input type="number">`).
2. **`getParams`:** läs fältet (`numOr('id', standard)`).
3. **Geometri/beräkning:** använd värdet i `getGeometryAt` eller `calculateMetrics`.
4. **`CONFIG_FIELDS`:** lägg till nyckel → id, så att spara/ladda fungerar. Saknas nyckeln i gamla filer används fältets standardvärde.
5. **`validate`:** lägg till gränser (positiv/icke-negativ via `POSITIVE_FIELDS` / `NON_NEGATIVE_FIELDS`) och ev. samband med andra fält.
6. **`HELP`:** lägg till en förklaring (och ev. minibild/`DRAWING_HL`), annars får fältet ingen hjälp.
7. **Guide/ordlista** och denna README, om begreppet är nytt.

### Ny kolumn i sågtabellen

Lägg till `<th>` i tabellhuvudet, en cell i `updateAll` (tabellraden), och ett `th:…`-id i `thKeys` i `initHelp` samt en post i `HELP`. Lägg till ett orensat värde i `getGeometryAt` om kolumnen kan bli orimlig.

### Ny valideringsregel

Lägg till ett anrop `add('error' | 'warn', [fält-id], 'Kort, vardaglig text', fix?)` i `validate`. Skriv meddelandet på enkel svenska, utan facktermer. `fix` är valfritt: `{ label, run }`.

### Ny version

Kopiera senaste filen till `paddelkonfigurator-vN.html`, bygg där, uppdatera versionsnumret på tre ställen och committa en fil per version (så har historiken hållits hittills).

## Testa

Det finns inga automatiska tester. Under utvecklingen har följande kontrollerats manuellt (och med webbläsarautomation):

- **Standardläge:** inga meddelanden, inga konsolfel, vikt ≈ 491 g.
- **Rundtur för konfiguration:** ändra värden → spara → ladda om sidan → ladda filen → alla fält och hela sågtabellen är identiska. Trasig fil, fel format och delvis fil.
- **Validering:** bladbredd 90 med råämne 88 (negativt sågdjup, "Öka råämnet"-knappen), ryggås 60/70, skuldra 0 (varning), stationsavstånd −5 (fatal), totallängd −5, skaftlängd −1 000 000 000 (ska inte hänga), spetsradie 60, skaft 2100.
- **Hjälp:** hover, fokus, fäst kort, Esc, skuggning i ritningen, tabellrubriker.
- **3D:** fokusknappar, zoom mot pekaren, flytt, dubbelklick, fullskärm och Esc.
- **CSP:** nedladdningar och alla funktioner ger inga överträdelser, medan externa anrop blockeras.

Ett naturligt nästa steg är att lägga rena funktioner (`getGeometryAt`, `validate`, `calculateMetrics`) i ett testbart format, se nedan.

## Idéer för fortsatt arbete

- **Dela upp i flera filer** (`index.html`, `styles.css`, `app.js` m.fl.) med vanliga `<script src>`/`<link>` utan `type="module"`, så att det fortfarande fungerar över `file://`. Alternativt ett litet bygge som slår ihop till en enda fil.
- **Tester** för de rena funktionerna (t.ex. med Node och ett enkelt testbibliotek eller Playwright mot filen).
- **Strikt CSP** genom att flytta inline-hanterarna till `addEventListener`.
- **Pekskärmsstöd** i 3D (dra/nyp) och ev. en flytande minipanel i fullskärmsläget.
- **Fokus på bladets båda sidor** i 3D, och en vy för tvärsnittet vid vald station.
- **Fler profiler:** t.ex. mjukare rygg- och kantövergångar i den färdigrundade STL-profilen så att den följer ryggås och kant.
- **Flerspråkighet** (texterna är samlade i `HELP`, guiden och meddelandena).
- **Egna träslag** och sparade förval.
- **Utskriftslayout** för sågtabellen med rubrik och konfigurationens mått.

## Kontakt och licens

© Andreas Nilsson, garagenisse@hotmail.com. Fri att använda och dela. (Texten är en kort formulering och ingen formell licens. Lägg till en `LICENSE`-fil om du vill ha en tydlig, till exempel MIT eller CC BY.)
