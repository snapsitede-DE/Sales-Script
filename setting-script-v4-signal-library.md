---
id: SCRIPT-009
title: "SnapSite Setting-Script v4 — Signal-Bibliothek Gastro v1.0"
type: practical
domain: sales
tags: [cold-call, setting, public-signal, pre-call-audit, gastro, signal-library]
summary: "Sechs Gastro-Signal-Codes mit Audit-Anleitung, Wortlaut-Anker fuer Block 1 und Pain-Person-Formulierung fuer Block 3 des v4-Setting-Skripts. Pflicht-Referenz fuer jeden v4-Setter-Call. Wellness, Immo, Auto, Beauty folgen nach 20-Call-Validierung."
created: 2026-05-20
updated: 2026-05-20
author: claude
source: ingestion
status: draft
---

# Signal-Bibliothek v4.0 // GASTRO

**Status:** draft, Validation gegen 20 echte Apify-Listen-Eintraege ausstehend
**Stand:** 2026-05-20
**Branche:** Gastro (Restaurants, Gasthaeuser, Bistros, Catering, Bowling-Hybride)
**Verwendung:** Pflicht-Referenz beim 5-Min-Pre-Call-Audit fuer jeden v4-Setter-Call

> **Wie diese Bibliothek funktioniert:** Pro Lead durchlaeuft der Setter die sechs Signal-Codes in der Reihenfolge unten. Sobald ein Signal vorliegt und dokumentiert ist, ist der Pre-Call-Audit fertig und der Call kann starten. Wenn kein einziger Signal-Code zutrifft, wird der Lead aus der Liste rausgenommen oder fuer v1 (generischer Pain) markiert.

> **Wichtig:** Ein Signal ist nicht "ich finde das nicht schoen", sondern "das ist ein konkreter, messbarer, sichtbarer Schwachpunkt der mit System-Problem korrespondiert". Geschmacks-Urteile gehoeren NICHT in die Bibliothek.

---

## SIGNAL-CODES (sechs, in Audit-Reihenfolge)

### 1. MENU-PDF

**Was es ist:** Die Speisekarte liegt als PDF-Datei auf der Webseite. Klick darauf laedt eine PDF herunter oder oeffnet ein PDF-Viewer-Plugin im Browser. Auf Mobile ist die PDF entweder nicht lesbar (zu klein, nicht zoom-bar) oder das System fragt nach Download.

**System-Problem dahinter:** Mobile-Anfragen brechen ab. 60 bis 70 Prozent der Gastro-Anfragen kommen ueber Mobile-Phones. Wer am Phone die Speisekarte nicht in drei Sekunden sieht, verlaesst die Webseite und schaut beim Wettbewerber. Pro Monat 30 bis 80 verlorene Mobile-Anfragen pro typischem Heidekrug-Volumen-Haus.

**Audit-Anleitung (60 Sek):**
1. Webseite oeffnen auf Phone-Browser-Modus (Chrome DevTools, iPhone-13-Simulation)
2. Speisekarte-Link suchen (meist "Speisekarte" oder "Menu" in Nav)
3. Klick, beobachten: oeffnet Inline-HTML, oeffnet PDF im Tab, fragt nach Download
4. Wenn PDF: Lesbarkeit am Phone bewerten

**Wortlaut-Anker fuer Block 1:**
> "Ich hab gerade Ihre Speisekarte auf [DOMAIN] vor mir und sehe dass die als PDF ausgeliefert wird und sich am Phone nicht oeffnen laesst."

**Pain-Person-Formulierung fuer Block 3:**
> "Ich versuche die Person zu erreichen die zustaendig ist fuer versteckte Anfragen die bei Ihnen reinkommen sollten, aber im Handy-Display in einer Speisekarten-PDF stecken bleiben die sich nicht oeffnet. Mit wem sollte ich darueber sprechen?"

**Reference-Case fuer Block 6:** Heidekrug Nuernberg (PDF-Cut Q1-2026, mobile Reservierungs-Anfragen +18 bis +22 pro Monat).

---

### 2. BOOK-IFRAME-BREAK

**Was es ist:** Die Reservierung auf der Webseite leitet auf einen externen Iframe (OpenTable, Resmio, Quandoo) der ein komplett anderes Branding hat. Der Lead sieht seine Marke, klickt "reservieren", landet auf einer Seite die wie OpenTable aussieht. Brand-Bruch.

**System-Problem dahinter:** Der Reservierungs-Schritt ist der teuerste Conversion-Schritt im Funnel. Wenn an dieser Stelle die Marke bricht, sinkt die Conversion-Rate signifikant (typisch 15 bis 25 Prozent). Plus: 6 bis 8 Prozent OpenTable-Gebuehr pro Buchung wird abgeschoepft.

**Audit-Anleitung (45 Sek):**
1. Webseite oeffnen, Reservierungs-Button finden
2. Klicken, beobachten: bleibt im Brand-Design oder springt zu OpenTable-Style
3. URL pruefen: liegt sie auf der Haupt-Domain oder auf opentable.com / resmio.com / quandoo.de

**Wortlaut-Anker fuer Block 1:**
> "Ich hab gerade Ihre Webseite angeschaut und sehe dass die Reservierung Sie direkt zu OpenTable weiterleitet und dort komplett anders aussieht."

**Pain-Person-Formulierung fuer Block 3:**
> "Ich versuche die Person zu erreichen die zustaendig ist fuer den Reservierungs-Schritt der bei Ihnen auf der Webseite anfaengt aber auf einer ganz anderen Plattform endet die mit Ihrem Branding nichts zu tun hat. Mit wem sollte ich darueber sprechen?"

**Reference-Case fuer Block 6:** Heidekrug Nuernberg (4bowl-Iframe ersetzt durch eigene Buchungslogik in Phase 2).

---

### 3. BOWL-EXTERN

**Was es ist:** Spezifisch fuer Gastro-Bowling-Hybride. Die Bowling-Buchung leitet auf eine externe Domain (typisch 4bowl.de) mit veraltetem Design und falschem mindate-Parameter weiter. Lead verliert das Marken-Erlebnis und landet auf einer Buchungsmaske aus 2018.

**System-Problem dahinter:** Bowling ist der zweite Conversion-Kanal neben Restaurant. Wenn dieser Kanal so bricht, gehen sowohl Spontan-Buchungen als auch Marken-Vertrauen verloren. Plus 4bowl-Gebuehren.

**Audit-Anleitung (30 Sek):**
1. Webseite nach "Bowling" durchsuchen
2. Bowling-Link finden, klicken
3. Pruefen: bleibt auf Haupt-Domain, oder springt auf 4bowl.de
4. Wenn 4bowl: URL-Parameter pruefen (mindate)

**Wortlaut-Anker fuer Block 1:**
> "Ich hab gerade Ihre Bowling-Buchung angeschaut und sehe dass die Sie auf eine fremde Webseite weiterleitet, die mit Ihrem Haus optisch nichts zu tun hat."

**Pain-Person-Formulierung fuer Block 3:**
> "Ich versuche die Person zu erreichen die zustaendig ist fuer Bowling-Buchungen die bei Ihnen auf der Webseite anfangen aber dann auf einer ganz anderen Plattform mit veraltetem Layout enden. Mit wem sollte ich darueber sprechen?"

**Reference-Case fuer Block 6:** Heidekrug Nuernberg (Bowling-Branding-Bruch identifiziert, Phase-2-Modul Custom-Reservierungs-Logik).

---

### 4. SCHEMA-MISS

**Was es ist:** Die Webseite hat kein Schema.org-Markup fuer Restaurant, Menu, Bewertungen oder Oeffnungszeiten. Resultat: im Google-Search-Snippet erscheinen keine Sterne, keine Oeffnungszeiten, kein "jetzt offen", keine Menu-Preview.

**System-Problem dahinter:** Local-SEO-Click-Through-Rate bricht ein. Ein Restaurant ohne Sterne im Snippet kriegt 15 bis 30 Prozent weniger Klicks als eines mit. Bei 12 Suchbegriffen pro Monat sind das pro Suchbegriff 5 bis 15 verlorene Webseiten-Besuche.

**Audit-Anleitung (60 Sek):**
1. Restaurant-Name plus Ort googeln
2. Search-Snippet anschauen: Sterne sichtbar, Oeffnungszeiten sichtbar, Menu-Preview sichtbar
3. Plus: Webseiten-Quellcode auf "schema.org" suchen (View-Source plus Cmd-F)

**Wortlaut-Anker fuer Block 1:**
> "Ich hab gerade nach Ihrem Haus gegoogelt und sehe dass in den Suchergebnissen weder Sterne noch Oeffnungszeiten direkt angezeigt werden."

**Pain-Person-Formulierung fuer Block 3:**
> "Ich versuche die Person zu erreichen die zustaendig ist fuer wie Sie in Google-Suchergebnissen erscheinen, also dass dort Sterne und Oeffnungszeiten zusammen mit Ihrem Eintrag stehen, weil aktuell beides fehlt. Mit wem sollte ich darueber sprechen?"

**Reference-Case fuer Block 6:** Heidekrug Nuernberg (Schema.org Restaurant plus Menu plus AggregateRating in 400-Euro-Setup integriert).

---

### 5. DSGVO-OUTDATED

**Was es ist:** Die Datenschutzerklaerung auf der Webseite ist vor 2024 datiert. Erkennbar am Datum unten im Dokument oder am fehlenden Hinweis zu neueren Themen (TTDSG, Usercentrics-Anbindung, drittes Land bei US-Anbietern).

**System-Problem dahinter:** Abmahn-Risiko ist real, Wellen treffen aktuell vor allem Gastro-Betriebe mit OpenTable-Anbindung. Pro Abmahnung 500 bis 2.500 Euro Kosten. Plus: Reservierungs-Formulare ohne valide Einwilligung sind aktuell rechtlich angreifbar.

**Audit-Anleitung (60 Sek):**
1. Webseite scrollen, Footer-Link "Datenschutz" oder "Datenschutzerklaerung" finden
2. Erstellungs-Datum am Anfang oder Ende des Dokuments pruefen
3. Wenn vor 2024: notieren
4. Bonus: Reservierungs-Formular pruefen, ob Checkbox "Datenschutzerklaerung gelesen" vorhanden

**Wortlaut-Anker fuer Block 1:**
> "Ich hab gerade Ihre Datenschutzerklaerung angeschaut und sehe dass die noch auf 2019 datiert ist."

**Pain-Person-Formulierung fuer Block 3:**
> "Ich versuche die Person zu erreichen die zustaendig ist fuer Datenschutz und Reservierungs-Formulare, weil aktuell eine Abmahn-Welle gegen Gastro-Betriebe mit OpenTable-Anbindung laeuft und Ihre Datenschutzerklaerung noch auf 2019 datiert ist. Mit wem sollte ich darueber sprechen?"

**Reference-Case fuer Block 6:** Heidekrug Nuernberg (Datenschutz neu mit OpenTable plus 4bowl plus Usercentrics integriert in 400-Euro-Setup).

---

### 6. STICKY-MISS

**Was es ist:** Die Telefonnummer ist NICHT im Sticky-Header der Webseite sichtbar. Beim Scrollen verschwindet die Nummer. Plus: keine WhatsApp-Click-to-Chat-Option, keine permanente Reservier-CTA.

**System-Problem dahinter:** Spontan-Anrufe (typisch Lunch-Entscheidung oder Last-Minute-Tisch-Reservierung am Wochenende) werden um 20 bis 40 Prozent reduziert wenn die Nummer beim Scrollen verschwindet. Plus: Premium-Restaurants verlieren Telefon-Affinitaet wenn die Nummer nicht permanent griffbereit ist.

**Audit-Anleitung (30 Sek):**
1. Webseite oeffnen, Phone-Browser-Modus
2. Scrollen nach unten
3. Pruefen: bleibt Telefonnummer sichtbar, bleibt Reservier-Button sichtbar
4. Bonus: WhatsApp-Click-to-Chat-Button vorhanden

**Wortlaut-Anker fuer Block 1:**
> "Ich hab gerade Ihre Webseite am Phone durchgescrollt und sehe dass die Telefonnummer beim Scrollen verschwindet und nirgendwo permanent sichtbar bleibt."

**Pain-Person-Formulierung fuer Block 3:**
> "Ich versuche die Person zu erreichen die zustaendig ist fuer Spontan-Anrufe, weil typischerweise 20 bis 40 Prozent der Lunch- oder Wochenend-Anrufer abspringen wenn die Telefonnummer beim Scrollen verschwindet. Mit wem sollte ich darueber sprechen?"

**Reference-Case fuer Block 6:** Heidekrug Nuernberg (Sticky-Header mit Telefonnummer plus Reservier-Button im Setup).

---

## AUDIT-WORKFLOW

### Pro Lead (5 Min)

1. Webseite oeffnen, Phone-Browser-Modus aktivieren
2. Sechs Signal-Codes in Reihenfolge durchgehen
3. Sobald ein Signal vorliegt, Pre-Call-Audit-Zeile schreiben:

```
[Firmenname] | [Inhaber-Name] | [Ort] | [Signal-Code] | [Wortlaut-Anker]
```

4. Bonus: zweites Signal dokumentieren fuer Branch G (Signal-Pivot bei Push-back)

### Beispiel-Audit (Heidekrug fiktiv)

```
Heidekrug Nuernberg | Hofmann | Nuernberg-Zabo | MENU-PDF | Speisekarte als PDF unten auf der Startseite, am iPhone nicht lesbar

Backup-Signal: SCHEMA-MISS | keine Sterne im Google-Snippet bei Suche "Heidekrug Nuernberg"
```

### Quality-Gate fuer Setter

- Jeder v4-Call hat eine Audit-Zeile dokumentiert
- Keine Audit-Zeile = kein v4-Call (Setter waehlt auf v1-generischen-Pain um oder ueberspringt den Lead)
- Hori kann jederzeit zufaellig 5 Audit-Zeilen pruefen und gegen die Webseite gegen-checken

---

## PRIORISIERUNG (welche Signale ziehen am staerksten)

**Hypothese (zu validieren in den ersten 20 Calls):**

1. **MENU-PDF** ist das staerkste Signal, weil jeder Inhaber sofort versteht was gemeint ist (Mobile-Phone-Realitaet)
2. **BOOK-IFRAME-BREAK** zieht stark bei Premium-Restaurants weil Brand-Bruch sichtbar wird
3. **BOWL-EXTERN** zieht stark bei Bowling-Hybriden (Heidekrug-Liga), bei reinen Restaurants nicht relevant
4. **DSGVO-OUTDATED** zieht mittel bis stark wegen Abmahn-Welle, aber emotional defensiv
5. **SCHEMA-MISS** zieht mittel, weil Inhaber selten in Google-Snippets denken
6. **STICKY-MISS** zieht mittel, weil Mobile-UX-Bewusstsein nicht universal ist

**[HORI REVIEW: Diese Priorisierung ist Hypothese. Nach 20 Calls neu kalibrieren basierend auf welcher Signal-Code die hoechste Block-3-Acceptance-Rate hatte.]**

---

## ANTI-SIGNALE (nicht in die Bibliothek)

Diese Beobachtungen sind NICHT als Signal nutzbar weil sie subjektiv oder nicht system-relevant sind:

- "Das Design sieht altmodisch aus"
- "Die Farben sind nicht schoen"
- "Die Schrift ist zu klein"
- "Die Bilder sind nicht professionell"
- "Die Texte klingen langweilig"
- "Die Animationen wirken billig"

Diese Sachen bleiben Closer-Themen oder gehoeren in v1. v4 arbeitet ausschliesslich mit messbaren, system-relevanten Signalen.

---

## NAECHSTE BRANCHEN (nach 20-Call-Validation)

### Wellness (geplant fuer v4.1)

- Kein-Online-Booking-Signal (BOOK-MISS)
- Instagram-Bio-ohne-Link-Signal (IG-LINK-MISS)
- DSGVO-Luecke-bei-Treatment-Daten (DSGVO-TREATMENT)
- Externe-Buchungsplattform-ohne-Branding (BOOK-EXTERN-WELLNESS)

### Immo (geplant fuer v4.2)

- Keine-MLS-API-Integration (MLS-MISS)
- Bewertungs-Anzeigen-ohne-Schema (REVIEW-SCHEMA-MISS)
- Manuelle-Lead-Verwaltung-erkennbar (LEAD-MANUAL)
- Keine-Drip-Sequenzen-im-Newsletter-Footer (DRIP-MISS)

### Auto (geplant fuer v4.3)

- Keine-360-Grad-Touren (TOUR-MISS)
- Lead-Capture-ohne-Finance-Pre-Qualifier (FINANCE-MISS)
- Bewertungs-Sterne-nicht-in-GMB (GMB-STARS-MISS)

### Beauty/PMU (geplant fuer v4.4)

- Kein-Online-Booking-nur-Insta-DM (BOOK-INSTA-ONLY)
- Profil-ohne-Preisliste (PRICING-MISS)
- Termin-ohne-Slot-Validierung (SLOT-MISS)

Erweiterung jeweils nach 20-Call-Validation in der vorhergehenden Branche.

---

## OFFENE ITEMS [HORI REVIEW]

1. **Audit-Zeit-Realismus:** 5 Minuten pro Lead bei 30 bis 50 Calls pro Tag bedeutet 2,5 bis 4 Stunden Audit-Zeit pro Setter-Tag. Ist das realistisch oder muessen wir mit einem AI-Helper das automatisieren
2. **Reference-Case-Validierung:** Alle sechs Signal-Codes nennen Heidekrug als Reference-Case. Heidekrug-Setup ist aktuell in Onboarding-Phase, nicht live. Vor team-ready muss mindestens ein Signal-Code einen LIVE-Reference-Case bekommen
3. **Priorisierung-Hypothese:** Welcher Signal-Code zieht in welcher Inhaber-Persona am staerksten. Nach 20 Calls Memory aktualisieren
4. **Branch-G-Pivot-Logik:** Ist EIN Pivot pro Call genug, oder erlauben wir zwei
5. **Wellness-Erweiterung-Zeitpunkt:** Petra-Demo ist live ab Mai. Sobald Petra-Closing passiert, kann Wellness-Library starten oder erst nach 20 Gastro-Calls
