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

## Cloudflare-Hosting (nach Freigabe)
Importiere nach der Veröffentlichungsfreigabe das private GitHub-Repository `pixa2001/LEVEL21` in Cloudflare unter **Workers & Pages → Pages → Import an existing Git repository**.

| Einstellung | Wert |
| --- | --- |
| Produktionsbranch | `main` |
| Framework-Preset | `None` |
| Stammverzeichnis | Repository-Stamm |
| Build-Befehl | Leer lassen |
| Build-Ausgabeverzeichnis | `dist` |

Eine eigene Domain kann nach dem ersten Deployment hinzugefügt werden. Die von Cloudflare vergebenen `pages.dev`-Adressen sind standardmäßig öffentlich erreichbar. Vor dem ersten Deployment die offenen Punkte in `AGENTS.md` klären. Siehe [Build-Konfiguration von Cloudflare Pages](https://developers.cloudflare.com/pages/configuration/build-configuration/) und [Vorschau-Deployments](https://developers.cloudflare.com/pages/configuration/preview-deployments/).

## Stand und Einschränkungen
- Kalenderzeiten sind Mustertermine. Kontakt erfolgt über WhatsApp; keine verbindliche Buchung, Datenbank oder Verfügbarkeitssynchronisierung.
- Impressum ist noch ein Entwurf, Datenschutzhinweise fehlen.
- Die Site ist bisher eine private Designvorschau. Das Paket ist keine öffentliche Veröffentlichung und legt selbst kein GitHub-Repository an.
