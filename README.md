# Geschenke – Geschenkplaner (iPhone-Web-App)

Pro Person und Jahr Geschenke planen, Ideen sammeln, Adventskalender füllen. Alles bleibt auf dem Gerät (localStorage),
Backups gehen als `.json` in deine eigene iCloud. Nichts wird an einen Server geschickt.

- **Personen**: Demnächst-Liste, pro Person die Termine des Jahres (24.12., Geburtstag…), Ideen ohne Datum und was du in anderen Jahren geschenkt hast.
- **Status** pro Eintrag: Idee → Geplant → Gekauft → Verschenkt (Chip antippen). Arten: Geschenk, Aktivität, Gutschein. Teile mit Häkchen, Preis, Link, Notiz.
- **Kalender**: alle Termine des Jahres inkl. Geburtstage. **Ideen**: Ideen-Pool + Suche über alle Jahre. **Advent**: 24 Türchen, geplant/bereit.
- **Face ID**: Mehr → Face ID einschalten (Passkey auf dem Gerät + Ersatz-Code). Sperrt beim Öffnen und nach einer wählbaren Zeit im Hintergrund.
- **Import aus Notizen**: Mehr → Aus Notizen importieren, bestehende Liste einfügen.

Design-Vorschau mit Beispieldaten: `design.html` (speichert nichts).

## Hosting
GitHub Pages (Settings → Pages → Branch `live`, `/ (root)`): https://pstoblg.github.io/care/
Der Loader `index.html` holt bei jedem Start `app.js`/`app.css` des neusten Commits auf `live` direkt von GitHub und behält eine Kopie (offline nutzbar).
Mehr → App-Version: nach Updates suchen / vorherige Version.

## Auf dem iPhone installieren
URL in **Safari** öffnen → Teilen → **Zum Home-Bildschirm**.

## iCloud-Backup (Kurzbefehl «Geschenke Save»)
Die App kopiert ihre Daten in die Zwischenablage und startet den Kurzbefehl, der `iCloud Drive/Geschenke/data.json` speichert.
Anleitung in der App unter Mehr. Alternativ: «Als .json exportieren» (Teilen-Menü → In Dateien sichern) und «.json laden».
