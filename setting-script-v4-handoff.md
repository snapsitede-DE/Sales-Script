---
id: SCRIPT-012
title: "SnapSite Setting-Script v4 — Hand-off-Sheet (Signal-Pattern)"
type: practical
domain: sales
tags: [cold-call, setting, handoff, closer, v4, public-signal]
summary: "Hand-off-Sheet Setter-zu-Closer fuer v4-Calls. Zusaetzliche Felder gegenueber v1: Signal-Code plus Wortlaut-Anker, Pain-Person-ID-Branch, Voicemail-Status, Signal-Pivot-Anzahl. Direkt nach jedem Call ausgefuellt, 60 Sekunden."
created: 2026-05-20
updated: 2026-05-20
author: claude
source: ingestion
status: draft
---

# V4 HAND-OFF-SHEET // SETTER ZU CLOSER

> **Direkt nach jedem Cold-Call ausfuellen.** 60 Sekunden pro Lead. Ohne Sheet kein Pitch-Termin im Closer-Kalender. Closer (Hori oder Kevin) liest 5 Min vor Pitch.

> **Unterschied zu v1-Handoff:** zusaetzliche Signal-Felder oben (welcher Signal-Code wurde im Block 1 verwendet, welcher Wortlaut-Anker, welcher Pain-Person-ID-Branch). Closer kann damit den Pitch exakt am Signal andocken.

---

## HAND-OFF-SHEET (pro gebuchtem Termin)

```
═══════════════════════════════════════════════
V4 SETTER → CLOSER HAND-OFF
═══════════════════════════════════════════════

LEAD-BASIS
  Firma:                ___________________________
  Inhaber-Name:         ___________________________
  Telefon:              ___________________________
  Email:                ___________________════════
  Webseite:             ___________________________
  Branche:              [ ] Gastro    [ ] Wellness  [ ] Immo
                        [ ] Auto      [ ] Beauty    [ ] sonstige
  Region/Ort:           ___________________________

V4 SIGNAL-CONTEXT (Pflicht)
  Signal-Code:          [ ] MENU-PDF
                        [ ] BOOK-IFRAME-BREAK
                        [ ] BOWL-EXTERN
                        [ ] SCHEMA-MISS
                        [ ] DSGVO-OUTDATED
                        [ ] STICKY-MISS
                        [ ] anderer: ____________________

  Wortlaut-Anker (Block 1):
  _______________________________________________
  _______________________________________________

  Backup-Signal (falls dokumentiert):
  _______________________________________________

  Pivot durchgefuehrt:  [ ] nein
                        [ ] ja, auf Backup-Signal

PAIN-PERSON-ID BRANCH (Block 3)
  [ ] Branch A: Lead ist Entscheider, ging zu Block 4
  [ ] Branch B: Lead war nicht Entscheider, Voicemail-Fallback
      Voicemail durchgestellt:  [ ] ja
                                [ ] nein, alternative Info erhalten
                                [ ] abgelehnt, Lead-Notiz ueberbracht
  [ ] Branch F: Was-soll-das, F1/F2/F3 durchgespielt
      Welcher Reframe:    [ ] F1  [ ] F2  [ ] F3
  [ ] Branch G: Signal-Verteidigung
      Pivot erfolgreich:  [ ] ja, neuer Pain identifiziert
                          [ ] nein, sauberer Walk-away

TERMIN
  Datum:                ___________________________
  Uhrzeit:              ___________________________
  Format:               [ ] Zoom  [ ] Telefon
  Closer:               [ ] Hori  [ ] Kevin
  24h-Pre-Frame:        [ ] geschickt am _______ um _______

═══════════════════════════════════════════════
DISCOVERY-NOTIZEN (Block 5)
═══════════════════════════════════════════════

S — SITUATION (wie kommen Anfragen rein)
  Antwort:              ___________________________
                        ___________________________

I — IMPLICATION (Anfrage-Volumen pro Monat ueber eigene Webseite)
  Antwort:              ___________________________
  Lead kennt Zahl?      [ ] ja, exakt
                        [ ] schaetzt
                        [ ] weiss nicht / "macht jemand anderes"

T — TRIGGER-EVENT (optional, falls gestellt)
  Trigger:              ___________________________
                        ___________________________
  Dringlichkeit:        [ ] hoch    [ ] mittel   [ ] niedrig

PAIN-REAKTION DES LEADS
  Hat das Signal getroffen?
  [ ] Ja, Lead hat Signal-Problem bestaetigt oder verstaerkt
  [ ] Teilweise, Lead war neutral
  [ ] Nein, Lead hat verteidigt (Branch G)
  Lead-Zitat (woertlich):
  _______________________________________________
  _______________________________________________

═══════════════════════════════════════════════
CLOSER-ROUTING
═══════════════════════════════════════════════

DIFFICULTY-TAG (Setter-Einschaetzung):
  [ ] EASY     — Lead hat Signal bestaetigt, Discovery klar, alleinig
  [ ] MEDIUM   — Lead schaetzt Zahlen, Trigger okay, Pivot war noetig
  [ ] SCHWER   — Lead war defensiv, multi-Decision-Maker, Vorerfahrung
                 mit Agentur negativ

→ EASY/MEDIUM bevorzugt zu Kevin
→ SCHWER bevorzugt zu Hori

═══════════════════════════════════════════════
OBJECTIONS WAEHREND DES CALLS
═══════════════════════════════════════════════

Welche Einwaende kamen?
  [ ] E1 "Wer hat Ihnen meine Nummer gegeben"
  [ ] E2 "Was kostet das"
  [ ] E3 "Schicken Sie mir was per Mail"
  [ ] E4 "Wir sind eigentlich zufrieden"
  [ ] E5 "Wir haben schon eine Agentur"
  [ ] E6 "Muss mit Partner sprechen"
  [ ] E7 "Keine neuen Dienstleister"
  [ ] E8 "Signal ist Absicht so" (Branch G triggered)
  [ ] E9 "Versuchen Sie es woanders" (Voicemail-Verweigerung)
  [ ] andere: ___________________________________

Setter-Notiz fuer Closer (was sollte im Pitch besonders beachtet werden):
  _______________________________________________
  _______________________________________________
  _______________________________________________

═══════════════════════════════════════════════
PRE-WORK FUER DEN LEAD
═══════════════════════════════════════════════

Lead bringt mit:
  [ ] Login Webseite
  [ ] Reservierungs-Zahlen letzte 4 Wochen (Gastro)
  [ ] Buchungs-Zahlen letzte 4 Wochen (Wellness)
  [ ] aktuelle Datenschutzerklaerung-Dokument (bei DSGVO-Signal)
  [ ] anderes: __________________________________

═══════════════════════════════════════════════
SIGNAL-REFERENZ-VORARBEIT FUER CLOSER
═══════════════════════════════════════════════

Closer soll im Pitch:
  [ ] Heidekrug-Story (PDF-Cut, +18 bis +22 Mobile-Anfragen) erzaehlen
  [ ] Live-Beispiel der Signal-Behebung zeigen (Demo bereit?)
  [ ] Phase-2-Module sofort ansprechen (wenn Lead "Was kommt dann")
  [ ] Sauberer Realismus zu SEO-Top-3 (kein Garantie-Pitch)

═══════════════════════════════════════════════
SETTER-NAME UND CALL-DAUER
═══════════════════════════════════════════════

Setter:               [ ] Kevin  [ ] Dennis
Call-Dauer:           ___ Min ___ Sek
Datum/Uhrzeit Call:   ___________________________
```

---

## Workflow

1. **Direkt nach Block 9 (Email-Capture im Cold-Call), bevor naechster Lead gewaehlt wird:** Setter fuellt Sheet aus. 60 Sek
2. **Sheet wird im Closer-CRM oder Slack-Channel `#pitch-leads` abgelegt**
3. **Closer (Hori oder Kevin) liest Sheet 5 Min vor dem Pitch**
4. **Closer baut Pitch um das Signal plus den Pain-Person-ID-Branch herum**, kein generischer Pitch

---

## Warum dieses Sheet existiert

Aus Hori-Aussage: "Closing safe wenn Termin steht. Aber Discovery fuehlt sich an wie Closing." Heisst, Closer macht im Pitch nochmal die Discovery, weil Setter-Notizen fehlen.

Mit diesem v4-Sheet zusaetzlich zum v1-Standard:
- Closer kennt das exakte Signal das im Block 1 genannt wurde
- Closer kennt die Pain-Reaktion des Leads woertlich
- Closer kann den Pitch an genau diesem Signal andocken (z.B. PDF-Speisekarte live im Browser oeffnen und Heidekrug-Vergleich machen)
- Closer weiss ob Voicemail-Branch oder Signal-Pivot war (Lead-Persona ist anders bei Voicemail-Pivot als bei Direkt-Entscheider)

---

## Quality-Gate fuer Setter

Setter-Bonus wird nur ausgezahlt fuer Termine bei denen das Sheet **vollstaendig** ausgefuellt ist plus das Signal-Code-Feld dokumentiert hat. Wenn Signal-Code-Feld leer (kein Pre-Call-Audit gemacht), zaehlt der Termin als nicht qualifiziert.

[HORI REVIEW: Quality-Gate mit Provisions-Modell abstimmen. Aktuell zahlt jeder sein eigenes Geld, Quality-Gate informell. Sobald Festgehalt-Setter-Setup steht, Sheet-Vollstaendigkeit zur Bonus-Trigger-Bedingung machen.]

---

## Beispiel-Sheet (real ausgefuellt, fiktional)

```
LEAD-BASIS
  Firma:                Gasthaus Loewen Erlangen
  Inhaber-Name:         Familie Wagner
  Telefon:              +49 9131 XXX XXX
  Email:                info@loewen-erlangen.de
  Webseite:             loewen-erlangen.de
  Branche:              [X] Gastro
  Region/Ort:           Erlangen, Bayern

V4 SIGNAL-CONTEXT
  Signal-Code:          [X] MENU-PDF
  Wortlaut-Anker:       Speisekarte als PDF aus 2019 unten auf der
                        Startseite, am iPhone Download statt Inline
  Backup-Signal:        DSGVO-OUTDATED (2018)
  Pivot durchgefuehrt:  [X] nein

PAIN-PERSON-ID BRANCH
  [X] Branch A: Lead ist Entscheider

TERMIN
  Datum:                23.05.2026
  Uhrzeit:              14:00
  Format:               [X] Zoom
  Closer:               [X] Kevin (Easy-Tag)
  24h-Pre-Frame:        [ ] noch zu schicken am 22.05. 14:00

DISCOVERY
  S: Anfragen kommen ueber Telefon, Reservierungs-Formular auf
     Webseite hat null Volumen
  I: Schaetzt 1 bis 3 Reservierungs-Anfragen pro Monat ueber Webseite
     Kennt Zahl: [X] schaetzt
  T: nicht gestellt
  Pain-Reaktion: [X] Ja, Lead hat bestaetigt
     Zitat: "Stimmt, das mit der PDF wollten wir schon mal aendern,
             ist nie passiert."

CLOSER-ROUTING
  Difficulty-Tag:       [X] EASY

OBJECTIONS:
  [X] E2 "Was kostet das" (mit Reframe abgewendet)

Setter-Notiz fuer Closer:
  Lead hat zugegeben dass das Signal ein Schwachpunkt ist. Erwartet
  im Termin konkrete Demo wie das geloest werden kann. Closer sollte
  die PDF-Cut-Mechanik live am Heidekrug-Beispiel zeigen.

PRE-WORK:
  [X] Login Webseite
  [X] Reservierungs-Zahlen letzte 4 Wochen

SIGNAL-REFERENZ-VORARBEIT:
  [X] Heidekrug-Story (PDF-Cut, +18-22) erzaehlen
  [X] Live-Beispiel der Signal-Behebung zeigen

Setter:                [X] Kevin
Call-Dauer:            3 Min 50 Sek
Datum/Uhrzeit Call:    20.05.2026, 10:42
```

---

## Quellen

- Hori-Insight 2026-04: "Closing safe wenn Termin steht, Discovery fuehlt sich wie Closing an"
- Hormozi $100M Lead Nurture Playbook, Setter-zu-Closer-Trennung
- v1-Handoff-Vorlage (SCRIPT-004) als Basis-Struktur
- v4-Signal-Bibliothek (SCRIPT-009) fuer Signal-Code-Liste
