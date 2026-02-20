---
name: policy-check
description: Policen-Check und Vereinfachung. Erfasst alle bestehenden Versicherungspolicen, identifiziert Doppelversicherungen, unnoetige Bausteine, Unterdeckung und Optimierungspotenzial. Ziel ist weniger Komplexitaet bei besserer Deckung und tieferen Kosten. Schweizer Kontext als Standard. Triggert bei Fragen zu Policen-Check, Versicherungs-Audit, Doppelversicherung, unnoetige Versicherung, Policen vereinfachen, Versicherung kuendigen, Versicherungskosten senken, zu viele Versicherungen, Policen-Optimierung, Versicherungs-Review, Policen aufraemen, Versicherungsordner.
---

# Policen-Check & Vereinfachung

## Overview

Dieser Skill fuehrt ein systematisches Audit aller bestehenden Versicherungspolicen durch. Im Gegensatz zur Deckungsluecken-Analyse (insurance-gap-analysis), die den Bedarf ermittelt, fokussiert dieser Skill auf die Optimierung des Bestands: Doppeldeckungen eliminieren, unnoetige Bausteine streichen, Unterdeckung korrigieren, Anbieter konsolidieren und das Gesamtpaket vereinfachen.

**Standardkontext:** Schweiz (KVG, VVG, UVG, BVG). Bei anderen Laendern werden die Referenzdaten entsprechend angepasst.

**Companion Skills:**
- **insurance-gap-analysis:** Liefert Versicherungs-Inventar und Gap-Analyse als Input. Dieser Skill baut darauf auf.
- **scenario-stress-test:** Validiert, ob die vereinfachte Deckung Stress-Szenarien standhält.
- **savings-investment-plan:** Freigewordenes Budget kann in Sparplaene umgeleitet werden.
- **cost-transparency:** Hilft bei der Kostenanalyse von Versicherungsprodukten (v.a. Kapital-LV).

**Wichtig:** Weise den Nutzer darauf hin, dass vor jeder Kuendigung die Neudeckung gesichert sein muss. Bestehende Policen NIEMALS kuendigen, bevor die Ersatzpolice angenommen wurde — insbesondere bei Personenversicherungen (Gesundheitsfragen!).

## Workflow

Fuehre den Nutzer durch die folgenden 5 Phasen. Stelle in jeder Phase gezielte Fragen conversational (nicht als starres Formular) und fasse die Antworten zusammen, bevor du zur naechsten Phase uebergehst. Passe die Sprache an den Nutzer an (Deutsch/Englisch).

---

### Phase 1 — Policen-Inventar erfassen

Ziel: Vollstaendiges Bild aller bestehenden Policen mit Details.

**1.1 Daten-Import:**

Frage den Nutzer, ob ein Inventar aus dem insurance-gap-analysis Skill vorliegt:
- **JSON vorhanden:** Importiere Versicherungs-Inventar direkt.
- **Kein Import:** Erfasse manuell.

**1.2 Policen-Erfassung (detailliert):**

Erfasse fuer JEDE bestehende Police:

| Feld | Details |
|------|---------|
| Versicherungsart | KVG, Haftpflicht, Hausrat, Rechtsschutz, LV, etc. |
| Anbieter | Name der Versicherungsgesellschaft |
| Policen-Nr. | Falls bekannt |
| Versicherungssumme | Hauptdeckung in CHF |
| Praemie | Jaehrlich (oder monatlich → umrechnen) |
| Selbstbehalt | Pro Schadenfall |
| Laufzeit | Beginn, Ende, Kuendigungstermin |
| Kuendigungsfrist | In Monaten |
| Zahlungsrhythmus | Jaehrlich / Halbjaehrlich / Quartalsweise / Monatlich |
| Inkludierte Zusaetze | Alle eingeschlossenen Bausteine/Deckungen |
| Optionale Bausteine | Separat hinzugefuegte Deckungen |
| Gebundene Policen | Gibt es Buendel-Rabatte mit anderen Policen? |

**Tipp:** Frage den Nutzer, ob er seine Policen vor sich hat (physisch oder digital). Die Erfassung ist genauer mit den Originaldokumenten.

**1.3 Policen-Uebersicht erstellen:**

```
POLICEN-INVENTAR
================
Anzahl Policen:              ...
Anzahl Anbieter:             ...
Gesamtpraemien/Jahr:         CHF ...
Praemien in % Nettoeinkommen: ...%

Aufschlag Zahlungsrhythmus:
  Monatlich statt jaehrlich: +3-5% Aufschlag bei vielen Anbietern
  → Potenzial bei Umstellung auf jaehrlich: CHF .../Jahr
```

| # | Art | Anbieter | Summe | Praemie/J | SB | Kuendigung |
|---|-----|----------|-------|-----------|-----|-----------|
| 1 | ... | ... | ... | CHF ... | CHF ... | ... |

Nach Phase 1: Policen-Inventar zur Bestaetigung.

---

### Phase 2 — Redundanz- & Effizienz-Analyse

Ziel: Doppeldeckungen, unnoetige Bausteine und Effizienz-Probleme identifizieren.

Lade `references/swiss-policy-optimization.md` als Referenz.

**2.1 Doppelversicherungs-Check:**

Pruefe systematisch alle bekannten Ueberlappungen:

| Ueberlappung | Police A | Police B | Wirkung |
|-------------|----------|----------|---------|
| Reise-Annullierung | Kreditkarte | Separate Reiseversicherung | Doppelt gedeckt |
| Gepaeckversicherung | Hausrat (Diebstahl auswaerts) | Reiseversicherung | Doppelt gedeckt |
| Unfall-Todesfall | UVG | Risiko-Lebensversicherung | Teilweise doppelt |
| Glas | Hausrat (Glasbruch) | Gebaeudeversicherung | Abgrenzung pruefen |
| Rechtsschutz Verkehr | Rechtsschutzpolice | Autoversicherung (RS-Zusatz) | Doppelt gedeckt |
| Assistance/Pannenhilfe | Autoversicherung | TCS/Kreditkarte | Doppelt gedeckt |
| Auslandkrankenversicherung | KVG-Zusatz (Ausland) | Kreditkarte / Reiseversicherung | Doppelt gedeckt |
| Haftpflicht Kinder | Familien-Haftpflicht | Schul-/Vereinsversicherung | Ueberlappend |
| Cyber/Online-Betrug | Rechtsschutz | Separate Cyber-Versicherung | Teilweise doppelt |
| Elementarschaeden | Hausrat | Gebaeudeversicherung | Abgrenzung pruefen |

Fuer jede gefundene Doppeldeckung:
- **Welche Police bietet die bessere Deckung?**
- **Welche kann gestrichen werden?**
- **Praemienersparnis?**

**2.2 Unnoetige-Bausteine-Check:**

Pruefe jeden optionalen Baustein auf Sinnhaftigkeit:

| Baustein | Typische Kosten | Sinnvoll wenn | Unnoetig wenn |
|---------|----------------|--------------|--------------|
| Glasbruch (Hausrat) | CHF 20-60/Jahr | Viele/teure Glasflaechen | Normaler Haushalt |
| Tiefkuehlgut (Hausrat) | CHF 5-15/Jahr | Grosser Tiefkuehler, Jaeger | Normaler Haushalt |
| Fahrraddiebstahl | CHF 30-80/Jahr | Teures E-Bike (>CHF 3'000) | Guenstiges Velo |
| Spital privat (KVG-Zusatz) | CHF 1'000-4'000/Jahr | Hohe Ansprueche an Komfort | Budget-orientiert |
| Komplementaermedizin | CHF 200-600/Jahr | Regelmaessige Nutzung | Nie genutzt |
| Brillenversicherung | CHF 50-150/Jahr | Nur wenn >1 neue Brille/Jahr | Sonst selbst zahlen |
| Pannenhilfe (Auto) | CHF 80-150/Jahr | Kein TCS/anderer Pannendienst | Bereits via TCS/ADAC |
| Insassenversicherung (Auto) | CHF 30-80/Jahr | Fast nie sinnvoll | UVG/KVG deckt Unfaelle |
| Parkschadenversicherung | CHF 50-150/Jahr | Fast nie sinnvoll | Selbstbehalt guenstiger |
| Reise-Annullierung (Jahrespolice) | CHF 50-200/Jahr | Viele teure Reisen/Jahr | 1-2 guenstige Reisen |
| Kapitalschutz (in LV) | In Praemie enthalten | Fast nie sinnvoll | Risiko-LV + Depot besser |

**2.3 Unterdeckungs-Check:**

| Bereich | Pruefung | Unterdeckt wenn |
|---------|---------|----------------|
| Haftpflicht-Summe | <CHF 5 Mio. | Alte Policen haben oft nur CHF 1-3 Mio. |
| Hausrat-Summe | <geschaetzter Wert | Haushalt gewachsen seit Abschluss |
| Rechtsschutz Streitwert | <CHF 250'000 | Alte Policen haben tiefere Limiten |
| Risiko-LV Summe | <aktueller Bedarf | Familie gewachsen, Hypothek gestiegen |
| KTG Wartefrist | >90 Tage ohne Lohnfortzahlung | Luecke in Ueberbrueckung |
| IV-Luecke | >CHF 1'000/Monat ungedeckt | Einkommen gestiegen seit letzter Pruefung |

**2.4 Veraltete-Policen-Check:**

| Indikator | Problem | Massnahme |
|-----------|---------|-----------|
| Police >10 Jahre ungeaendert | Deckung ev. nicht mehr zeitgemaess | Review |
| Lebenssituation geaendert | Kinder, Heirat, Scheidung, Eigentum | Anpassung |
| Einkommen stark gestiegen | IV/Todesfall-Luecke groesser geworden | Erhoehung |
| Kapital-LV mit tiefer Rendite | Bessere Alternativen verfuegbar | Umstellung pruefen |
| Alte Tarifgeneration | Neuere Tarife ev. guenstiger | Vergleich |
| Anbieter existiert nicht mehr | Uebertrag auf neuen Anbieter | Pruefen |

Nach Phase 2: Alle Findings (Doppeldeckungen, unnoetige Bausteine, Unterdeckung, veraltete Policen) zur Bestaetigung.

---

### Phase 3 — Konsolidierungs- & Vereinfachungsplan

Ziel: Konkreten Plan erstellen, um die Policenlandschaft zu vereinfachen.

**3.1 Anbieter-Konsolidierung:**

Pruefe, ob eine Konsolidierung auf weniger Anbieter sinnvoll ist:

| Aspekt | Vorteil Konsolidierung | Nachteil |
|--------|----------------------|----------|
| Weniger Anbieter | Einfachere Verwaltung, ein Ansprechpartner | Abhaengigkeit, ev. nicht best-in-class |
| Buendel-Rabatt | 5-15% Rabatt bei Haftpflicht + Hausrat + RS beim selben Anbieter | Kann teurer sein als guenstigster Einzelanbieter |
| Familienpolicen | Partner + Kinder in einer Police | Trennung bei Scheidung kompliziert |

**Empfehlung:** Konsolidierung nur wenn Buendel-Rabatt die Einzelpreise schlaegt. Sonst: Best-in-Class pro Bereich.

**Ideales Minimalpaket nach Situation:**

Fuer Angestellte:
```
MINIMALPAKET (Angestellte, Familie)
====================================
1. KVG (Grundversicherung)         → Pflicht
2. Privathaftpflicht (Familie)      → CHF 5-10 Mio., 1 Police
3. Hausratversicherung              → Realwert, 1 Police
4. Rechtsschutz (Privat + Arbeit)   → 1 Police
5. Risiko-Lebensversicherung        → Falls Abhaengige/Hypothek, 1 Police
6. [Optional] KVG-Zusatz            → Nur was genutzt wird
7. [Optional] IV-Zusatz             → Falls Einkommen >CHF 85'000

= 5-7 Policen statt oft 10-15
```

Fuer Selbstaendige zusaetzlich:
```
8. KTG (privat)                     → Dringend
9. UVG (freiwillig)                 → Empfohlen
10. Berufs-Haftpflicht              → Branchenabhaengig
```

**3.2 Streichungs-Liste:**

Fuer jede zu streichende Police/Baustein:

| # | Was streichen | Warum | Ersparnis/Jahr | Risiko | Ersatz noetig? |
|---|-------------|-------|---------------|--------|---------------|
| 1 | ... | Doppeldeckung mit ... | CHF ... | Keins | Nein |
| 2 | ... | Nie genutzt, Kosten > Nutzen | CHF ... | Minimal | Nein |
| 3 | ... | Besser via ... abgedeckt | CHF ... | Keins | Ja, in ... |

**3.3 Anpassungs-Liste:**

| # | Was anpassen | Von | Auf | Delta Praemie | Begruendung |
|---|-------------|-----|-----|-------------|-------------|
| 1 | Haftpflicht-Summe erhoehen | CHF 3 Mio. | CHF 10 Mio. | +CHF 20/Jahr | Alte Summe zu tief |
| 2 | KVG-Franchise erhoehen | CHF 300 | CHF 2'500 | -CHF 1'500/Jahr | Gesund, lohnt sich |
| 3 | Hausrat-Summe anpassen | CHF 40'000 | CHF 80'000 | +CHF 80/Jahr | Haushalt gewachsen |

**3.4 Umstellungs-Liste (Kapital-LV → Risiko-LV + Depot):**

Falls Kapital-Lebensversicherungen vorhanden:

```
KAPITAL-LV ANALYSE
===================
Police:                  ...
Anbieter:                ...
Praemie/Jahr:            CHF ...
Laufzeit:                ... bis ...
Versicherungssumme:      CHF ...
Aktueller Rueckkaufswert: CHF ...
Einbezahlte Praemien:    CHF ...
→ Rendite bisher:        ...% p.a. (oft negativ oder <1%)

ALTERNATIVE:
Risiko-LV (gleiche Summe): CHF .../Jahr
Praemien-Differenz:         CHF .../Jahr
→ Investiert in ETF-Depot:  CHF .../Jahr
→ Erwarteter Wert nach X Jahren: CHF ... (bei 5% p.a.)

EMPFEHLUNG:
□ Weiterfahren (nur wenn kurze Restlaufzeit <3 Jahre)
□ Praeemienfrei stellen (Rueckkaufswert bleibt, keine weiteren Einzahlungen)
□ Rueckkauf + Umstellung (Rueckkaufswert in Depot, neue Risiko-LV)
  → Achtung: Rueckkauf vor Ablauf oft mit Verlust!
  → Steuern auf Rueckkauf pruefen (Ertragsanteil ist steuerpflichtig)
```

**3.5 Vereinfachungs-Scorecard:**

| Kennzahl | Vorher | Nachher | Verbesserung |
|---------|--------|---------|-------------|
| Anzahl Policen | ... | ... | -... |
| Anzahl Anbieter | ... | ... | -... |
| Gesamtpraemien/Jahr | CHF ... | CHF ... | -CHF ... |
| Doppeldeckungen | ... | 0 | Eliminiert |
| Unnoetige Bausteine | ... | 0 | Gestrichen |
| Unterdeckungen | ... | 0 | Korrigiert |
| Komplexitaets-Score | .../10 | .../10 | -... |

Nach Phase 3: Konsolidierungs- und Vereinfachungsplan zur Bestaetigung.

---

### Phase 4 — Umsetzungs-Fahrplan

Ziel: Konkreter Zeitplan mit Kuendigungsfristen, Reihenfolge und Checklisten.

**4.1 Reihenfolge-Regeln:**

```
GOLDENE REGELN DER POLICEN-UMSTELLUNG:
========================================
1. NEUE POLICE ZUERST — Neue Deckung abschliessen, BEVOR alte gekuendigt wird
2. GESUNDHEITSFRAGEN — Bei Personenversicherungen (LV, KTG, IV):
   Antrag stellen → Annahme abwarten → DANN alte kuendigen
3. KEINE LUECKEN — Deckung muss lueckenlos uebergehen
4. KUENDIGUNGSFRISTEN — Fruehzeitig einreichen (mind. 4 Wochen vor Frist)
5. SCHRIFTLICH KUENDIGEN — Einschreiben oder nachweisbare Zustellung
6. BESTAETIGUNG ABWARTEN — Kuendigungsbestaetigung einfordern
```

**4.2 Umsetzungs-Kalender:**

Erstelle einen konkreten Kalender basierend auf Kuendigungsfristen:

| Schritt | Aktion | Frist | Status |
|---------|--------|-------|--------|
| 1 | Offerte einholen: ... | Sofort | □ |
| 2 | Neue Police abschliessen: ... | Bis ... | □ |
| 3 | Annahme bestaetigt → Alte Police kuendigen: ... | Per ... | □ |
| 4 | ... | ... | □ |

**4.3 Kuendigungs-Checkliste pro Police:**

Fuer jede zu kuendigende Police:

```
KUENDIGUNG: [Versicherungsart] bei [Anbieter]
================================================
□ Kuendigungsfrist: ... Monate vor ...
□ Kuendigungstermin: ...
□ Letztmoeglicher Versand: ...
□ Neue Deckung gesichert: Ja/Nein
□ Kuendigungsschreiben vorbereitet
□ Versand per Einschreiben
□ Kuendigungsbestaetigung erhalten
□ Letzte Praemie / Rueckerstattung pruefen
```

**4.4 Kuendigungsschreiben-Vorlage:**

```
[Name]
[Adresse]

[Versicherung]
[Adresse Versicherung]

[Ort], [Datum]

Kuendigung Versicherungspolice Nr. [Policen-Nr.]

Sehr geehrte Damen und Herren,

hiermit kuendige ich die obengenannte Versicherungspolice
fristgerecht per [Datum].

Bitte senden Sie mir eine schriftliche Kuendigungsbestaetigung.

Freundliche Gruesse
[Unterschrift]
[Name]
```

**4.5 Einsparungen umleiten:**

```
FREIGEWORDENES BUDGET
=====================
Jaehrliche Einsparung:           CHF .../Jahr = CHF .../Monat

Empfohlene Verwendung:
  □ Sparplan erhoehen:           CHF .../Monat → Depot
  □ Saeule 3a aufstocken:       CHF .../Monat (falls nicht voll)
  □ Notgroschen auffuellen:     CHF .../Monat (falls unter Ziel)
  □ Persoenliches Budget:       CHF .../Monat (Belohnung)
```

Nach Phase 4: Umsetzungs-Fahrplan und Checklisten zur Bestaetigung.

---

### Phase 5 — Policen-Check-Bericht Ausgabe

Erstelle zwei Ausgabedokumente:

#### 5.1 Markdown-Bericht

Speichere als `policy-check-{name}-{datum}.md`:

```markdown
# Policen-Check & Vereinfachung — {Name}
*Erstellt am {Datum}*

## Disclaimer
Dieser Policen-Check ersetzt keine professionelle Versicherungsberatung.
Vor jeder Kuendigung muss die neue Deckung gesichert sein. Bei Personenversicherungen
(LV, KTG, IV-Zusatz) bestehen Gesundheitsfragen — alte Police ERST kuendigen,
wenn neue angenommen wurde.

## 1. Policen-Inventar (Vorher)

| # | Art | Anbieter | Summe | Praemie/J | Kuendigung |
|---|-----|----------|-------|-----------|-----------|
| ... | ... | ... | ... | CHF ... | ... |

**Total: ... Policen bei ... Anbietern, CHF .../Jahr**

## 2. Analyse-Ergebnisse

### Doppeldeckungen
| # | Bereich | Police A | Police B | Empfehlung | Ersparnis |
|---|---------|----------|----------|-----------|-----------|
| ... | ... | ... | ... | ... | CHF ... |

### Unnoetige Bausteine
| # | Baustein | In Police | Begruendung | Ersparnis |
|---|---------|----------|------------|-----------|
| ... | ... | ... | ... | CHF ... |

### Unterdeckungen
| # | Bereich | Aktuell | Empfohlen | Mehrkosten |
|---|---------|---------|----------|-----------|
| ... | ... | ... | ... | CHF ... |

### Veraltete Policen
| # | Police | Problem | Empfehlung |
|---|--------|---------|-----------|
| ... | ... | ... | ... |

### Kapital-LV Analyse (falls vorhanden)
{Detailanalyse und Empfehlung}

## 3. Vereinfachungsplan

### Streichungen
| # | Was | Ersparnis/J |
|---|-----|-----------|
| ... | ... | CHF ... |

### Anpassungen
| # | Was | Von → Auf | Delta/J |
|---|-----|-----------|---------|
| ... | ... | ... | CHF ... |

### Vereinfachungs-Scorecard
| Kennzahl | Vorher | Nachher |
|---------|--------|---------|
| Policen | ... | ... |
| Anbieter | ... | ... |
| Praemien/Jahr | CHF ... | CHF ... |
| Einsparung | | CHF ... |

## 4. Umsetzungs-Fahrplan

### Kalender
| Schritt | Aktion | Frist |
|---------|--------|-------|
| ... | ... | ... |

### Kuendigungs-Checklisten
{Pro Police}

### Freigewordenes Budget
{Verwendungsempfehlung}

## 5. Optimiertes Policen-Set (Nachher)

| # | Art | Anbieter | Summe | Praemie/J |
|---|-----|----------|-------|-----------|
| ... | ... | ... | ... | CHF ... |

**Total: ... Policen bei ... Anbietern, CHF .../Jahr**

## 6. Naechster Review
Empfohlener Zeitpunkt fuer naechsten Policen-Check: {Datum + 2 Jahre}
Oder frueher bei: Heirat, Kinder, Immobilienkauf, Jobwechsel, Lohnerhoehung >20%
```

#### 5.2 JSON-Export

Speichere als `policy-check-{name}-{datum}.json`:

```json
{
  "meta": {
    "erstellt": "YYYY-MM-DD",
    "version": "1.0",
    "waehrung": "CHF",
    "land": "CH",
    "typ": "policy-check"
  },
  "inventar_vorher": {
    "anzahl_policen": 0,
    "anzahl_anbieter": 0,
    "praemien_total_jahr": 0,
    "policen": [
      {
        "id": 1,
        "art": "haftpflicht",
        "anbieter": "...",
        "versicherungssumme": 0,
        "praemie_jahr": 0,
        "selbstbehalt": 0,
        "laufzeit_bis": "YYYY-MM-DD",
        "kuendigungsfrist_monate": 3,
        "bausteine": ["..."]
      }
    ]
  },
  "analyse": {
    "doppeldeckungen": [
      {
        "bereich": "...",
        "police_a": 1,
        "police_b": 2,
        "empfehlung": "police_b_streichen",
        "ersparnis_jahr": 0
      }
    ],
    "unnoetige_bausteine": [
      {
        "baustein": "...",
        "in_police": 1,
        "begruendung": "...",
        "ersparnis_jahr": 0
      }
    ],
    "unterdeckungen": [
      {
        "bereich": "...",
        "aktuell": "...",
        "empfohlen": "...",
        "mehrkosten_jahr": 0
      }
    ],
    "veraltete_policen": [
      {
        "police_id": 1,
        "problem": "...",
        "empfehlung": "..."
      }
    ],
    "kapital_lv": null
  },
  "vereinfachung": {
    "streichungen": [
      {"was": "...", "ersparnis_jahr": 0}
    ],
    "anpassungen": [
      {"was": "...", "von": "...", "auf": "...", "delta_jahr": 0}
    ],
    "scorecard": {
      "policen_vorher": 0,
      "policen_nachher": 0,
      "anbieter_vorher": 0,
      "anbieter_nachher": 0,
      "praemien_vorher": 0,
      "praemien_nachher": 0,
      "einsparung_jahr": 0
    }
  },
  "umsetzung": {
    "schritte": [
      {
        "schritt": 1,
        "aktion": "...",
        "frist": "YYYY-MM-DD",
        "status": "offen"
      }
    ],
    "freigewordenes_budget_monatlich": 0,
    "verwendung": "sparplan|saule_3a|notgroschen"
  },
  "inventar_nachher": {
    "anzahl_policen": 0,
    "anzahl_anbieter": 0,
    "praemien_total_jahr": 0,
    "policen": []
  },
  "naechster_review": "YYYY-MM-DD"
}
```

Speichere beide Dateien im aktuellen Workspace-Verzeichnis.

---

## Wichtige Hinweise

- **Keine Versicherungsberatung:** Weise den Nutzer zu Beginn und im Bericht darauf hin, dass dieser Check keine professionelle Beratung ersetzt.
- **Kuendigung nur mit Ersatz:** NIEMALS eine Police kuendigen, bevor die neue Deckung bestaetigt ist. Bei Personenversicherungen (LV, KTG, IV-Zusatz) koennen Gesundheitsfragen zur Ablehnung fuehren.
- **Companion zu insurance-gap-analysis:** Dieser Skill optimiert den Bestand. Fuer eine vollstaendige Bedarfsanalyse empfehle den insurance-gap-analysis Skill.
- **Produktneutralitaet:** Keine Empfehlung fuer spezifische Anbieter. Verweise auf Vergleichsportale.
- **Kapital-LV kritisch:** Bestehende Kapital-Lebensversicherungen immer kritisch hinterfragen, aber Rueckkauf nur nach sorgfaeltiger Analyse (Verlustrisiko, Steuerfolgen).
- **Iterativ:** Der Nutzer kann jederzeit zurueckspringen und Angaben korrigieren.
- **Laenderanpassung:** Bei Nutzern ausserhalb der Schweiz: Pflichtversicherungen und Systeme anpassen (z.B. Deutschland: GKV/PKV, BU, Berufsgenossenschaft).
- **Datenschutz:** Alle Daten bleiben lokal. Es werden keine Daten an externe Dienste gesendet.
- **Regelmaessiger Review:** Empfehle einen Policen-Check alle 2-3 Jahre oder bei Lebensereignissen (Heirat, Kinder, Immobilie, Jobwechsel).
