# SnapSite Sales-Stack — Setting-Skripte

> **Status:** drei aktive Setting-Skript-Familien (v1, v3, v4) plus Closing-Skript v1. v2 wurde durch v3 abgeloest.
> **Stand:** 2026-05-20

---

## Welche Version wann nutzen

| Version | Branche | Pre-Call-Zeit | Block-Struktur-Kern | Wann nutzen |
|---|---|---|---|---|
| **v1** | Gastro / Wellness | 20 Min Apify-Liste, 1 Pain-Zeile pro Lead | Disarmer plus Pain-Drop (generisch) | Wenn keine Audit-Zeit fuer einzelne Leads, generische Branchen-Pains reichen |
| **v3** | Immobilienmakler | 60 Sek pro Lead, ein auffaelliges Detail | Curiosity-Gap plus Pre-Frame plus SPIN-Implication | Wenn Branche Immo und Discovery-Tiefe wichtig |
| **v4** | Gastro (Wellness, Immo, Auto, Beauty folgen) | 5 Min Pre-Call-Audit pro Lead mit dokumentiertem Signal-Code | Signal-Opener plus Take-Away plus Pain-Person-ID plus Voicemail-Fallback | Wenn Setter Audit-Zeit hat und konkretes Signal dokumentieren kann |

Setter waehlt zwischen v1 und v4 je nach Verfuegbarkeit der Audit-Zeit. Beide bleiben team-ready.

---

## v1 — Cold-Call-Setting-Skript Gastro / Wellness

**Status:** team-ready, released 2026-04-30
**Quality-Gate:** 20 echte Setter-Calls dokumentiert, dann v1.1 mit kalibrierten Pains

### Files

| Datei | Inhalt | Wer liest |
|---|---|---|
| `setting-script-v1.html` und `.md` | Master, wortwoertlich plus FAQ plus Hand-off plus Tonalitaet | Setter (auswendig) |
| `setting-script-v1-cheatsheet.html` und `.md` | 1-Seiten-Schnellreferenz | Setter (am Telefon) |
| `setting-script-v1-objections.html` und `.md` | Einwand-Cards mit Power-Blame | Setter (Lernhilfe) |
| `setting-script-v1-handoff.html` und `.md` | Hand-off-Sheet visuell | Setter und Closer |
| `setting-script-v1-onboarding.md` und `.html` | 3-Tage-Onboarding fuer neue Setter | Setter (Tag 1-3) |
| `setting-script-v1-roleplay.md` | Trockenlauf 5 Lead-Profile | Hori als Trainer |
| `setting-script-v1-slack-announcement.md` | Slack-Vorlage | Hori |

### Pending Hori-Reviews v1

- Pain-Bibliothek Block 2 (Hypothesen, Validierung nach 20 Calls)
- Referenz-Phase-Block 5 (real bis Datum X oder rauswerfen)
- E2-Schmerzgrenze-Notfall (drinlassen oder rauswerfen)

---

## v3 — Cold-Call-Setting-Skript Immobilienmakler

**Status:** team-ready, released 2026-05-09, Roleplay-Pflicht vor Roll-out
**Quality-Gate:** 20 echte Setter-Calls plus Audio-Aufnahme

### Files

| Datei | Inhalt |
|---|---|
| `setting-script-v3.md` | Master fuer Immo-Nische, Curiosity-Gap-Pattern, SPIN-Implication, Phil-Knight-Story |

### Pending Hori-Reviews v3

- Reimann-Hannover-Story (real oder anonymisieren)
- Branchen-Strategie (Immo zusaetzlich oder als Hauptbranche)
- Roleplay-Termin fixieren

### Branch-Map v3

- F1, F2, F3 Sub-Branches fuer "Was-soll-das"-Reactions
- A bis E Walk-away-Branchen analog v1
- 24h-WhatsApp aktiv im Call zugesagt

---

## v4 — Cold-Call-Setting-Skript Public-Signal-Opening (Hormozi-Indeed-Pattern)

**Status:** draft, Roleplay-Pflicht vor Roll-out, Quality-Gate 20 echte Calls vor team-ready
**Stand:** 2026-05-20
**Branche v4.0:** Gastro (Wellness, Immo, Auto, Beauty folgen nach Validation)
**Pattern-Trigger:** Hormozi-Truck-Recruit-SaaS-1:1-Cold-Call

### Files

| Datei | Inhalt | Wer liest |
|---|---|---|
| `setting-script-v4.md` | Master mit 10-Block-Struktur, 7 Walk-away-Branchen inkl Voicemail-Fallback und Signal-Pivot | Setter (auswendig) |
| `setting-script-v4-signal-library.md` | Signal-Bibliothek Gastro (6 Codes: MENU-PDF, BOOK-IFRAME-BREAK, BOWL-EXTERN, SCHEMA-MISS, DSGVO-OUTDATED, STICKY-MISS) | Setter (Pre-Call-Audit) |
| `setting-script-v4-cheatsheet.md` | 1-Seiten-Schnellreferenz mit Audit-Checkliste und Block-1-bis-9-Wortlaut | Setter (am Telefon) |
| `setting-script-v4-objections.md` | Einwand-Suite mit 9 Reframes inkl pattern-spezifischen E8 (Signal-Verteidigung) und E9 (Voicemail-Verweigerung) | Setter (Lernhilfe) |
| `setting-script-v4-handoff.md` | Hand-off-Sheet mit Signal-Code-Feldern und Pain-Person-ID-Branch-Tracking | Setter und Closer |
| `setting-script-v4-roleplay.md` | Trockenlauf-Drehbuch 5 Gastro-Personas (Direkt-Entscheider, signal-skeptisch, Gatekeeper, defensiv, Signal-Verteidiger) | Hori als Trainer |

### Was unterscheidet v4 von v1 und v3

- **Block 1 referenziert ein konkretes Web-Signal** das Setter im 5-Min-Pre-Call-Audit dokumentiert hat (PDF-Speisekarte, OpenTable-Branding-Bruch, etc.). Nicht generisch.
- **Block 3 ist Pain-Person-Identifikation** (analog Hormozi-Truck-Recruit "ich suche die Person zustaendig fuer..."). Lead muss sich selbst als Entscheider outen.
- **Voicemail-Fallback** als strukturelle Branch wenn Lead nicht Entscheider ist. Setter bekommt die Nachricht ans Ziel ohne Folge-Recall.
- **Branch G (Signal-Pivot)** wenn Lead das Signal verteidigt: maximal EIN Pivot auf Backup-Signal, sonst sauberer Walk-away ohne Argumentation.

### Pending Hori-Reviews v4

- Heidekrug-Reference-Zahlen in Block 6 (18 bis 22 zusaetzliche Reservierungs-Anfragen pro Monat nach PDF-Cut) muessen real bestaetigt werden
- Signal-Bibliothek-Validierung gegen 20 echte Apify-Listen-Eintraege
- Branch-G-Pivot-Logik (EIN Pivot oder zwei)
- Voicemail-Fallback-Wortlaut in DACH-Telefonkultur

---

## Closing — Pitch-Termin (NUR Closer)

| Datei | Inhalt | Wer liest |
|---|---|---|
| `closing-script-v1-objections.md` | 11 Closing-Reframes-Vorrat (Worker-vs-Entrepreneur, Phil-Knight, Sephora-Identity, Pain-of-Change) | Hori und Kevin im Closer-Modus |

> **Setter darf Closing-Reframes NICHT verwenden.** Wenn Lead in Closing-Themen rutscht, delegiert Setter mit "Genau das klaert mein Kollege im Termin."

---

## Skill

| Datei | Zweck |
|---|---|
| `.claude/skills/setting-script-snapsite/SKILL.md` | Anwendung, Bewertung, Iteration der Skripte via Claude. Erweitert um v3 und v4 |

---

## Pflicht-Workflows (alle Versionen)

### Pre-Call-Research

- **v1:** 20 Min Apify-Liste durch Atlas/ChatGPT, 1 Pain-Zeile pro Lead
- **v3:** 60 Sek pro Lead, ein auffaelliges Detail von Webseite oder ImmoScout
- **v4:** 5 Min Pre-Call-Audit pro Lead mit dokumentiertem Signal-Code und Wortlaut-Anker

Ohne Pre-Call-Research kein Call.

### 24h-Pre-Frame WhatsApp (Pflicht nach jedem gebuchten Termin)

```
Hey [VORNAME], kurz Bestaetigung fuer morgen [UHRZEIT]:

Kevin schaut sich gemeinsam mit Ihnen [SIGNAL-PROBLEM v4 / PAIN v1 /
LANDINGPAGE-Mechanik v3] konkret an. 15 Minuten, danach entscheiden Sie.

Bringen Sie [PRE-WORK] mit, dann legen wir direkt los.

Bis morgen, [SETTER-NAME]
```

Schuetzt Show-Rate.

### Hand-off-Sheet (Pflicht nach jedem gebuchten Termin)

Setter fuellt direkt nach Email-Capture das Sheet aus, bevor naechster Lead gewaehlt wird. 60 Sekunden. Closer liest 5 Min vor Pitch.

- v1: `setting-script-v1-handoff.md`
- v4: `setting-script-v4-handoff.md` (zusaetzliche Signal-Felder)
- v3: integriert im v3-Skript, kein separates Sheet

---

## Versions-Historie

| Version | Datum | Status | Aenderung |
|---|---|---|---|
| v1.0 | 2026-04-30 | team-ready | Initial Release Gastro/Wellness, 10 Files, 5 Setting-Einwaende, Hormozi plus CLOZE plus Belfort |
| v1.1 (geplant) | nach 20 Calls | draft | Pain-Bibliothek validiert, Referenz-Hammer-Status final |
| v2 | 2026-05 (vermutlich) | abgeloest durch v3 | 90-Sek-Format mit WHO-Bestaetigung, Schmunzler-Momente, AHA-Pain-Zahlen |
| v3 | 2026-05-09 | team-ready | Immobilienmakler, Curiosity-Gap plus Pre-Frame plus SPIN, sechs Walk-away-Branchen plus F1/F2/F3 |
| v4 | 2026-05-20 | draft | Public-Signal-Opening-Pattern, Hormozi-Indeed-Adaption, Signal-Bibliothek Gastro, Voicemail-Fallback strukturell |

---

## Quellen-Stack (alle Versionen)

- Hormozi $100M Lead Nurture Playbook (STAR, BAMFAM, 24h-Pre-Frame)
- Hormozi $100M Closing Playbook (When/Then, Pain-Mirror, Power-Blame, Phil-Knight-Story)
- Hormozi Sales Objections Quizlet (Setting-relevante Reframes)
- Hormozi Truck-Recruit-SaaS-1:1-Beispiel (Indeed-Pattern fuer v4)
- CLOZE-Framework (v1-Backbone)
- Cole-Gordon-Take-Away (v3 und v4 Block 2)
- SPIN-Selling-Implication-Question (v3 Block 3)
- Belfort Straight Line Tonalitaet (v1)
- Reddit Senior Sales Trainer (Permission-Pattern v1)

---

## Naechste Schritte

1. Hori reviewt v4 Pending-Items (Heidekrug-Zahlen, Signal-Bibliothek, Branch-G-Logik, Voicemail-Wortlaut)
2. Roleplay-Termin v4 mit Kevin und Dennis fixieren
3. v4 Pilot mit 20 Gastro-Calls dokumentiert
4. Nach 20 Calls: v4 Status auf team-ready oder v4.1 mit kalibrierten Signalen
5. Nach Gastro-Validation: v4-Signal-Library um Wellness erweitern (project_synysspace fuer Petra-Demo)
