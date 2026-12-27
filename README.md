# LEVEL21 — Website-Übergabe an Codex

**Stand:** 27.12.2026  
**Referenz:** https://level21-football-training.beamylily3.chatgpt.site  
**Quellstand:** b3a43fc00ab970622221df99bb2cad95664ffab2

Die Website in `dist/` wurde aus der zuletzt bereitgestellten Version unverändert übernommen. Dieses Übergabepaket enthält keine ChatGPT-Site-Hostingkonfiguration, keine Git-Metadaten und keine Zugangsdaten.

## Start in Codex
1. ZIP entpacken und den entpackten Ordner in Codex öffnen.
2. `AGENTS.md` von Codex lesen lassen.
3. Lokale Vorschau über einen einfachen HTTP-Server starten, zum Beispiel:
   ```bash
   python3 -m http.server 8000 --directory dist
   ```
   Danach http://localhost:8000 im Browser aufrufen.
4. Neues privates GitHub-Repository LEVEL21 anlegen oder ein vorhandenes privates Repository wählen. Dateien aus diesem Ordner als unveränderte Ausgangsversion committen.

## Struktur
- `AGENTS.md`: Design- und Entwicklungsregeln für Codex
- `CODEX-STARTPROMPT.txt`: direkt verwendbarer Startauftrag
- `dist/index.html`: vollständige Website (HTML, CSS, JS)
- `dist/impressum.html`: vorbereitete Impressumsseite
- `dist/assets/`: Logo, Bilder und lokale Schriften inkl. Fontlizenzen

## GitHub Pages

Der Workflow **LEVEL21 veröffentlichen** stellt `dist/` direkt als statische Website bereit. Vor dem ersten Deployment die in `AGENTS.md` aufgeführten Punkte für den öffentlichen Start klären.

1. In [Settings → Pages](https://github.com/pixa2001/LEVEL21/settings/pages) unter **Source** die Option **GitHub Actions** wählen. Bei GitHub Free setzt Pages ein öffentliches Repository voraus. Ein privates Repository wird mit GitHub Pro unterstützt.
2. Unter [Actions](https://github.com/pixa2001/LEVEL21/actions) den Workflow **LEVEL21 veröffentlichen** für `main` manuell starten.
3. Nach erfolgreichem Deployment steht die öffentliche Adresse in den Pages-Einstellungen und im Workflow-Lauf.

## Stand und Einschränkungen
- Kalenderzeiten sind Mustertermine. Kontakt erfolgt über WhatsApp; keine verbindliche Buchung, Datenbank oder Verfügbarkeitssynchronisierung.
- Impressum ist noch ein Entwurf, Datenschutzhinweise fehlen.
- Die Site ist bisher eine private Designvorschau. Das Paket ist keine öffentliche Veröffentlichung und legt selbst kein GitHub-Repository an.
