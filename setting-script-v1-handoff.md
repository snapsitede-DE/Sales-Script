---
id: SCRIPT-004
title: "SnapSite Setting-Script v1 — Setter-zu-Closer Hand-off-Template"
type: practical
domain: sales
tags: [cold-call, setting, handoff, closer, kevin, dennis, hori]
summary: "Strukturiertes Hand-off-Template das Setter direkt nach jedem Cold-Call ausfuellt. Liefert Closer alles was er fuer den Pitch braucht."
created: 2026-04-30
updated: 2026-04-30
author: claude
source: ingestion
status: draft
---

# Hand-off-Template — Setter zu Closer

> **Direkt nach jedem Cold-Call ausfuellen.** 30-60 Sekunden pro Lead. Wenn nicht ausgefuellt, kommt der Pitch-Termin im Closer-Kalender ohne Kontext rein und Hori / Kevin muss in den ersten 10 Min die Discovery-Arbeit nochmal machen — Pulver verbrennt.

> **Hori-Anforderung:** Closing-Rate ist hoch, sobald der Termin steht — der Engpass ist die Uebergabe. Dieses Template loest das.

---

## Hand-off-Sheet (pro gebuchtem Termin)

```
═══════════════════════════════════════════════
SETTER → CLOSER HAND-OFF
═══════════════════════════════════════════════

LEAD-BASIS
  Firma:                ___________________________
  Inhaber-Name:         ___________________________
  Telefon:              ___________________________
  Email:                ___________________________
  Webseite:             ___________________________
  Branche:              [ ] Gastro  [ ] Premium-Wellness
  Region/Ort:           ___________________________

TERMIN
  Datum:                ___________________________
  Uhrzeit:              ___________________________
  Format:               [ ] Zoom  [ ] Telefon
  Closer:               [ ] Hori  [ ] Kevin  [ ] Dennis
  24h-Pre-Frame:        [ ] geschickt am _______ um _______

═══════════════════════════════════════════════
SETTER-NOTIZEN AUS DEM CALL
═══════════════════════════════════════════════

PAIN (welche der drei aus Block 2 hat genickt?)
  [ ] Pain 1: ___________________________________
  [ ] Pain 2: ___________________________________
  [ ] Pain 3: ___________________________________
  Eigene Pain-Aussage des Leads (woertlich):
  _______________________________________________
  _______________________________________________

S — SITUATION (Web-Anfragen pro Woche)
  Antwort:              ___________________________
  Lead kennt Zahl?      [ ] ja, exakt
                        [ ] schaetzt
                        [ ] weiss nicht / „macht Frau / Mitarbeiter"

T — TRIGGER-EVENT (was hat sich gerade veraendert)
  Trigger:              ___________________________
                        ___________________________
  Dringlichkeit:        [ ] hoch (klar definierter Trigger)
                        [ ] mittel (vage „sollten mal")
                        [ ] niedrig (kein Trigger, will nur reden)

A — AUTHORITY
  [ ] alleinig entscheidend
  [ ] mit Partner (kommt zum Termin: ja / nein)
  [ ] mit 2. Geschaeftsfuehrer (kommt zum Termin: ja / nein)

═══════════════════════════════════════════════
CLOSER-ROUTING
═══════════════════════════════════════════════

DIFFICULTY-TAG (Setter-Einschaetzung):
  [ ] EASY — Lead kennt Zahlen, klarer Trigger, alleinig, nickt offen
  [ ] MEDIUM — Lead schaetzt Zahlen, Trigger okay, alleinig oder Partner
  [ ] SCHWER — Lead kennt nichts, kein Trigger, mehrere Entscheider,
              skeptisch oder hat schlechte Vorerfahrung mit Agentur

→ EASY/MEDIUM bevorzugt zu Kevin oder Dennis
→ SCHWER bevorzugt zu Hori

═══════════════════════════════════════════════
OBJECTIONS WAEHREND DES SETTER-CALLS
═══════════════════════════════════════════════

Welche Einwaende kamen waehrend des Calls?
  [ ] Schicken Sie was zu
  [ ] Was kostet das
  [ ] Wir machen das selbst
  [ ] Keine Zeit
  [ ] Muss mit Partner sprechen
  [ ] Schon mal so eine Agentur gehabt
  [ ] Lassen Sie mich nachdenken
  [ ] andere: ___________________________________

Setter-Notiz fuer Closer (was sollte Hori / Kevin im Pitch besonders
beachten? z.B. „Lead war sehr skeptisch wegen Vorerfahrung mit XY"):
  _______________________________________________
  _______________________________________________
  _______________________________________________

═══════════════════════════════════════════════
PRE-WORK FUER DEN LEAD
═══════════════════════════════════════════════

Lead bringt mit:
  [ ] Login Webseite
  [ ] Login Buchungssystem (Wellness)
  [ ] Wochen-Reservierungs-Zahl (Gastro)
  [ ] Auslastungs-Daten letzte 4 Wo (Wellness)
  [ ] anderes: __________________________________

═══════════════════════════════════════════════
REFERENZ-PHASE-FLAG
═══════════════════════════════════════════════

[ ] Setter hat Block 5 (Referenz-Hammer) genutzt
    → Lead erwartet, dass „grosser Teil der Investition uebernommen wird"
    → Closer muss im Pitch klaeren wie genau das aussieht
[ ] Setter hat Block 5 NICHT genutzt
    → Standard-Pitch ohne Referenz-Erwartung

═══════════════════════════════════════════════
SETTER-NAME UND CALL-DAUER
═══════════════════════════════════════════════

Setter:               [ ] Kevin  [ ] Dennis
Call-Dauer:           ___ Min ___ Sek
Datum/Uhrzeit Call:   ___________________________
```

---

## Workflow

1. **Direkt nach Block 7 (Hand-off im Cold-Call), bevor naechster Lead gewaehlt wird:** Setter fuellt Sheet aus. 30-60 Sek.
2. **Sheet wird im Closer-CRM oder Slack-Channel #pitch-leads abgelegt.**
3. **Closer (Hori / Kevin) liest Sheet 5 Min vor dem Pitch.**
4. **Closer baut Pitch um die genannten Pains und Trigger-Events herum** — kein generischer Pitch.

---

## Warum dieses Sheet existiert

Aus Hori-Aussage: „Closing safe wenn Termin steht. Aber Discovery fuehlt sich an wie Closing." Heisst — Closer macht im Pitch nochmal die Discovery, weil Setter-Notizen fehlen. Pulver verbrennt.

Mit diesem Sheet:
- Closer kennt vor dem Pitch: Pain, Zahlen, Trigger, Authority, Objections
- Closer startet Pitch direkt mit „Sie haben Kevin gesagt dass [PAIN] das groesste Thema ist — schauen wir uns das jetzt konkret an Ihrer Webseite an"
- Pitch verkuerzt sich um 10-15 Min, Close-Rate steigt

---

## Quality-Gate fuer Setter

Setter-Bonus / Provision wird nur ausgezahlt fuer Termine bei denen das Sheet **vollstaendig** ausgefuellt ist. Wenn Felder leer (z.B. „weiss nicht" durchgehend), zaehlt der Termin als „nicht qualifiziert" — Termin-Buchung okay, aber kein Bonus.

[HORI REVIEW: Quality-Gate-Regel mit Provisions-Modell abstimmen. Aktuell zahlt jeder sein eigenes Geld → Quality-Gate vorerst informell. Sobald Festgehalt-Setter-Setup steht (Hori-Plan), Sheet-Vollstaendigkeit zur Bonus-Trigger-Bedingung machen.]

---

## Beispiel-Sheet (real ausgefuellt, fiktional)

```
LEAD-BASIS
  Firma:                Hotel Adler Klagenfurt
  Inhaber-Name:         Familie Berger
  Telefon:              +43 XXX XXX
  Email:                info@hotel-adler.at
  Webseite:             hotel-adler.at
  Branche:              [X] Gastro
  Region/Ort:           Klagenfurt, Kaernten

TERMIN
  Datum:                03.05.2026
  Uhrzeit:              14:00
  Format:               [X] Zoom
  Closer:               [X] Kevin (Easy-Tag)
  24h-Pre-Frame:        [ ] noch zu schicken am 02.05. 14:00

PAIN (Block 2)
  [X] Pain 1: PDF-Karte aus 2018, kein Online-Reservierungs-Tool
  [ ] Pain 2: OpenTable-Gebuehren
  [X] Pain 3: Insta-Account tot
  Eigene Pain-Aussage:
  „Wir haben letzte Woche fuenf Gaeste an die Konkurrenz verloren weil
   die ueber Google direkt buchen konnten und wir nur ein Telefon
   anbieten."

S — SITUATION
  Antwort:              ca. 4-6 Reservierungen pro Woche ueber Webseite
  Lead kennt Zahl?      [X] schaetzt

T — TIMING
  Trigger-Event:        Saison startet Mai, Konkurrenz hat neue Webseite
                        gemacht
  Dringlichkeit:        [X] hoch

A — AUTHORITY
  [X] alleinig entscheidend (Vater Berger)

DIFFICULTY-TAG:         [X] EASY

OBJECTIONS:
  [X] Was kostet das (mit Reframe abgewendet)

Setter-Notiz fuer Closer:
  Lead hat zwei Mal nach Preis gefragt, jedes Mal mit Reframe abgelenkt.
  Erwartet konkrete Zahl im Termin. Hat selbst gesagt „wir koennen
  vier-stellig investieren". Pre-Frame fuer 2,5-3,5k Range.

PRE-WORK:
  [X] Login Webseite
  [X] Wochen-Reservierungs-Zahl (Gastro)

REFERENZ-PHASE-FLAG:
  [X] Block 5 GENUTZT
      → Vater Berger erwartet, dass grosser Teil uebernommen wird
      → Closer muss klaeren: Foerder-Sync moeglich? Cashflow-Raten?

Setter:                [X] Kevin
Call-Dauer:            4 Min 40 Sek
Datum/Uhrzeit Call:    30.04.2026, 11:23
```

---

## Quellen

- Eigenes SnapSite-Hori-Insight: „Closing safe wenn Termin steht, Discovery fuehlt sich wie Closing an" — Hand-off-Sheet schliesst genau diese Luecke
- $100M Lead Nurture Playbook (Hormozi), Setter-zu-Closer-Trennung
- Philip/DXR Mastermind (R-028 in Reference-Index): Setter-Closer-Architektur, Quality-Gate-Logik
