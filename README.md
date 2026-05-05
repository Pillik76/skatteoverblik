# Skatteoverblik SE — Tax Calculator

Desktop app til dansk skattepligtig med udlandsophold (§33a og andre lande).

---

> ### Inden du forventer et resultat — læs dette først
>
> Appen kræver **to ting** før skatteberegningen låses op:
>
> 1. **Alle 12 måneders lønsedler** skal være indlæst (PDF-filer for hele kalenderåret)
> 2. **Alle 365 dage i rejsekalenderen** skal være udfyldt med et opholdsland
>
> Mangler der én lønseddel eller én enkelt dag i kalenderen, vises der **ingen skatteberegning**.  
> Det kan godt tage lidt tid at udfylde kalenderen første gang — plan en time til det.

---

## Download og installation

### Trin 1 — Download programmet

👉 **[Klik her for at åbne download-siden](https://github.com/Pillik76/skatteoverblik-se/releases/latest)**

På siden der åbner: scroll ned til bunden og klik på **Assets** for at folde listen ud — klik derefter på **TaxCalculator.exe** for at downloade.

Eller download direkte (klik og gem filen):  
👉 **[TaxCalculator.exe — direkte download](https://github.com/Pillik76/skatteoverblik-se/releases/download/v2026.2.0/TaxCalculator.exe)**

---

### Trin 2 — Kør programmet

1. Find den downloadede `TaxCalculator.exe` fil (typisk i `Downloads`-mappen)
2. Dobbeltklik på filen
3. Windows viser en sikkerhedsadvarsel — klik **"Flere oplysninger"** og derefter **"Kør alligevel"**  
   *(dette er normalt for intern software der ikke er signeret af Microsoft)*
4. Appen åbner i et nyt vindue

---

### Trin 3 — Opsætning første gang

1. Klik **Vælg mappe…** og peg på mappen med dine lønsedler (PDF-filer)
2. Klik **Gem og fortsæt** — du er nu på dashboardet

---

### Trin 4 — Indlæs dine lønsedler

1. Vælg det år du vil beregne skat for (f.eks. 2025) øverst i appen
2. Klik **Læs lønsedler** — appen finder og læser automatisk alle PDF-lønsedler i din mappe
3. Du skal have **alle 12 måneders lønsedler** for at få et komplet resultat  
   *(mangler der måneder, vises tallene kun for de måneder der er indlæst)*

---

### Trin 5 — Udfyld rejsekalenderen

Dette er det vigtigste trin — **skatteberegningen er låst indtil alle dage er udfyldt**.

1. Klik på fanen **Rejsekalender**
2. Vælg et sted nederst (f.eks. Danmark, Taiwan) og klik på dagene i kalenderen for at markere hvor du var
3. Hold **Shift** nede og klik på en anden dag for at udfylde en hel periode på én gang — f.eks. en måned i Taiwan
4. Alle 365 dage i året skal udfyldes — appen viser løbende hvor mange dage der mangler
5. Når kalenderen er komplet vises en grøn status øverst

> **Tip:** Brug rejserapporter, boardingkort eller kalender som kilde. Det er vigtigt at dagene er korrekte da §33a-grænsen (maks. 42 dage i Danmark per rullende 6 måneder) beregnes direkte fra disse data.

---

### Trin 6 — Se skatteberegningen

Når lønsedler er indlæst **og** rejsekalenderen er komplet låses skattefanen op automatisk:

- **Skat-fanen** viser dansk og taiwansk skatteberegning, forventet refusion og §33a-status
- **Eksporter PDF** genererer et revisorvenligt arbejdspapir du kan sende til din revisor
- **§33a-status** viser grøn (sikker), gul (tæt på grænsen) eller rød (grænsen overskredet)

---

### Krav

- Windows 10 eller 11 (64-bit)
- Ingen installation nødvendig — ingen admin-rettigheder kræves
- Ingen internetforbindelse kræves til grundfunktioner

> **Virker appen ikke når du dobbeltklikker?**  
> Du mangler sandsynligvis WebView2 — installer det her:  
> [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)  
> (er næsten altid allerede installeret på Windows 11)

---

## Hvad appen gør

- **Rejsekalender** — log daglige opholdslande med ugedage, ugenumre og DK-dags-tæller per måned
- **§33a overvågning** — rullende 6-måneders vindue med grøn/gul/rød status (grænse: 42 dage)
- **Lønseddelsparsing** — læser PDF-lønsedler og udtrækker skattelinjer automatisk
- **Dansk skatteberegning** — AM-bidrag, A-skat, §33a lempelse, AM-lempelse
- **Taiwansk skatteberegning** — residency-check (183-dages regel), progressiv/flat skat, TWD/DKK kurs
- **Revisor PDF** — arbejdspapir med rubrikmapping, scenarieanalyse og §33a kalender

---

## Dine data er private

Al data gemmes **kun på din egen maskine** — ingenting sendes til andre:

```
%LOCALAPPDATA%\TaxCalculator\
├── settings.json       ← app-indstillinger
├── travel-store.json   ← rejsekalender
├── parsed\             ← parsede lønsedler
└── cache\              ← valutakurser
```

---

## Versionshistorik

Se [CHANGELOG.md](CHANGELOG.md) for hvad der er nyt i hver version.

---

## Mangler dit land?

Appen understøtter i øjeblikket Danmark og Taiwan. Har du et udlandsophold i et andet land og ønsker støtte for det?

👉 **[Klik her for at anmode om et nyt land](https://github.com/Pillik76/skatteoverblik-se/issues/new?title=Lande-request:+%5Bskriv+land+her%5D&body=Hvilket+land+mangler+du+support+for%3F%0A%0ALand%3A+%0AÅrstal%3A+%0AEkstra+info+%28valgfrit%29%3A)**

Skriv blot landets navn i formularen — intet GitHub-kendskab kræves.

---

## Vigtigt

Skatteberegningen er en **foreløbig vurdering** og skal godkendes af en revisor inden indberetning til SKAT.
