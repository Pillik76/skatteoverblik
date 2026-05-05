# Skatteoverblik — Tax Calculator

Desktop app til dansk skattepligtig med udlandsophold (§33a / Taiwan / Frankrig).  
Beregner dansk og taiwansk skat, sporer rejsedage og genererer revisorvenlig PDF.

> Udviklet til brug for Siemens Gamesa-ansatte på Taiwan-assignment, men kan tilpasses andre udlandsophold.

---

## Hvad appen gør

- **Rejsekalender** — log daglige opholdslande med ugedage, ISO ugenumre og DK-dags-tæller per måned
- **§33a overvågning** — rullende 6-måneders vindue med grøn/gul/rød status (grænse: 42 dage)
- **Lønseddelsparsing** — læser PDF-lønsedler og udtrækker skattelinjer automatisk
- **Dansk skatteberegning** — AM-bidrag, A-skat, §33a lempelse, AM-lempelse
- **Taiwansk skatteberegning** — residency-check (183-dages regel), progressiv/flat skat, TWD/DKK kurs
- **Revisor PDF** — arbejdspapir med rubrikmapping, scenarieanalyse og §33a kalender
- **Indstillinger** — skatregel-versioner, backup/restore af rejsekalender

---

## Krav

| Krav | Version |
|---|---|
| Windows | 10 eller 11 (64-bit) |
| WebView2 | Installeret (følger med Edge / Windows 11) |

> Hvis WebView2 mangler: download [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/).

---

## Installation

1. Download `TaxCalculator.exe` fra [Releases](../../releases/latest)
2. Dobbeltklik — SmartScreen advarer første gang → klik **Flere oplysninger → Kør alligevel**
3. Vælg mappen med dine lønsedel-PDF'er ved første opstart
4. Appen er klar

Ingen installer, ingen admin-rettigheder, ingen internetforbindelse krævet til grundfunktioner.

---

## Første opstart

1. Klik **Vælg mappe…** og peg på din lønseddelmappe (f.eks. `C:\Lønsedler\2025\`)
2. Klik **Gem og fortsæt**
3. Klik **Læs lønsedler** for at parse PDF'erne
4. Udfyld rejsekalenderen for det valgte år
5. Skatteberegningen låses op når alle dage er udfyldt

---

## Dine data

Al data gemmes **udelukkende lokalt** på din egen maskine:

```
%LOCALAPPDATA%\TaxCalculator\
├── settings.json       ← app-indstillinger
├── travel-store.json   ← rejsekalender
├── parsed\             ← parsede lønsedler (JSON)
└── cache\              ← valutakurser
```

Ingen data sendes til eksterne servere. Appen kontakter kun:
- `fxratesapi.com` for TWD/DKK månedskurser (valgfrit)
- GitHub for opdatering af skatregel-JSON (valgfrit)

---

## Versioner

Se [CHANGELOG.md](CHANGELOG.md) for ændringer per version.

---

## Kendte begrænsninger

- Kun Windows (WebView2 kræves)
- Lønsedler skal være PDF fra SAP/Siemens Gamesa-layout
- Skatteberegning er en **foreløbig vurdering** — skal godkendes af revisor inden indberetning

---

## Licens

Privat brug. Må ikke distribueres videre uden tilladelse.
