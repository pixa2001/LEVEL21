# LEVEL21 — Codex-Projektanweisungen

## Ziel
Übernimm dieses vorhandene Webprojekt als Ausgangsbasis. Es ist die zuletzt bereitgestellte private Vorschau der Website von Daniel Martinez (LEVEL21 – Individual Football Training). **Kein Redesign, kein Rebuild mit einer neuen Vorlage.** Der vorhandene Quellcode in `dist/` ist die maßgebliche Designreferenz.

## Verbindliche Designregeln
- Seite rein monochrom: schwarzer Hintergrund, Weiß und Graustufen. Keine neuen Akzentfarben.
- Original-LEVEL21-Logo, transparentes PNG, zentral und prominent im oberen Bereich. Nicht neu zeichnen oder verändern.
- Oswald Bold für große, hohe, sportliche Überschriften; Inter für Fließtext und Navigation. Lokale Schriftdateien beibehalten.
- Offene, flüssige Abschnitte mit großzügigem Abstand, ohne umrandete Karten. Bestehende Typografie, Bildaufteilung, Abstände und Layout beibehalten, soweit eine Änderung nicht ausdrücklich beauftragt wird.
- Alle fünf Original-Trainingsfotos unverändert behalten. Schwarz-Weiß-Kontrast, Ausschnitte und Überblendungen sind im CSS geregelt. Daniels Gesicht im Titelfoto sichtbar halten.
- Obere Navigation dauerhaft sichtbar (sticky), schwarz, mit weißem WhatsApp-Symbol; direkter Kontakt zu Daniel über den bestehenden WhatsApp-Link.
- Responsive Darstellung auf Smartphone, Tablet und Desktop erhalten.

## Bestehende Funktionalität
- Interaktiver Kalender mit Sonntags-Terminen, Monatsnavigation und ausgewähltem Sonntag.
- Vorläufige Gruppen: 09:00 Uhr (6–8 Jahre), 10:00 Uhr (8–10 Jahre), 11:00 Uhr (11–14 Jahre).
- Unverbindlicher WhatsApp-Anfrage-Dialog mit vorausgefülltem Datum und Altersgruppe; keine verbindliche Reservierung oder Live-Verfügbarkeit.
- Trainerprofil, Bildergalerie und separate Impressumsseite.

## Workflow
1. Prüfe zuerst die vorhandenen Dateien, insbesondere `dist/index.html`, und öffne die Site unverändert im Browser.
2. Erstelle eine Ausgangsversion im privaten GitHub-Repository LEVEL21. Nicht veröffentlichen oder das Repository öffentlich machen, bevor der Auftraggeber zustimmt.
3. Bewahre den bestehenden Quellcode. Bevor du größere Änderungen durchführst, frage nach dem gewünschten Umfang. Behebe funktionale Fehler und ändere nur das Beauftragte.
4. Überprüfe nach Änderungen die Desktop-/Mobilansicht, Kalender-Monatswechsel und Sonntagsauswahl, WhatsApp-Link sowie Impressumsnavigation. Keine echten Nachrichten verschicken.
5. GitHub Pages: Verwende `dist` als statisches Ausgabeverzeichnis. Die Site braucht aktuell keinen Build-Befehl, keine Datenbank, keine Node-Abhängigkeiten und keine API-Schlüssel.
6. Ein späteres Buchungssystem mit Supabase ist optional und muss separat abgestimmt werden. Keine erfundenen Teilnehmerdaten oder unbestätigten Termine.

## Vor öffentlichem Start
- Geschäftsanschrift, E-Mail, weitere erforderliche Angaben im Impressum und Datenschutzerklärung vervollständigen und fachlich prüfen lassen.
- Bestätigte Trainingszeiten, Trainingsort, Preise und Verfügbarkeit eintragen.
- Einverständnis für die öffentliche Nutzung der Trainingsfotos klären, insbesondere für die abgebildeten Kinder.
- Keine Zugangsdaten veröffentlichen. Private GitHub-Repo-Sichtbarkeit schützt den Quellcode, nicht die Fotos auf einer später öffentlichen Website.
