# Skatteoverblik — Tax Calculator

Desktop app til dansk skattepligtig med udlandsophold (§33a / Taiwan / Frankrig).

---

## Download og installation

### Trin 1 — Download programmet

👉 **[Klik her for at åbne download-siden](https://github.com/Pillik76/skatteoverblik/releases/latest)**

På siden der åbner: scroll ned til bunden og klik på **Assets** for at folde listen ud — klik derefter på **TaxCalculator.exe** for at downloade.

Eller download direkte (klik og gem filen):  
👉 **[TaxCalculator.exe — direkte download](https://github.com/Pillik76/skatteoverblik/releases/download/v2026.2.0/TaxCalculator.exe)**

---

### Trin 2 — Kør programmet

1. Find den downloadede `TaxCalculator.exe` fil (typisk i `Downloads`-mappen)
2. Dobbeltklik på filen
3. Windows viser en sikkerhedsadvarsel — klik **"Flere oplysninger"** og derefter **"Kør alligevel"**  
   *(dette er normalt for intern software der ikke er signeret af Microsoft)*
4. Appen åbner i et nyt vindue

---

### Trin 3 — Første gang du åbner appen

1. Klik **Vælg mappe…** og peg på mappen med dine lønsedler (PDF-filer)
2. Klik **Gem og fortsæt**
3. Klik **Læs lønsedler** for at indlæse dine lønsedler automatisk
4. Udfyld rejsekalenderen for det valgte år dag for dag
5. Skatteberegningen låses op når alle dage er udfyldt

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

## Vigtigt

Skatteberegningen er en **foreløbig vurdering** og skal godkendes af en revisor inden indberetning til SKAT.
