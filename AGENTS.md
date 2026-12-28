# Anleitung für KI-Agenten: homeplan-3d

Eigenständige Version des 3D-Hauses. **Die Quelle der Wahrheit ist `../homeplan`.** Zuerst `../homeplan/AGENTS.md` lesen.

## Nicht hier bearbeiten

Diese Dateien überträgt `../homeplan/sync-3d.py`; Änderungen hier gehen beim nächsten Abgleich verloren:

- `js/*.js`
- `local/wohnung-daniel.js` (wird aus `homeplan/local/custom.js` erzeugt)
- `mapping` in `config.json`
- die `?v=`-Nummern dieser Skripte in `index.html`

Stattdessen in `homeplan` ändern und dort abgleichen:

```bash
cd ../homeplan
python sync-3d.py --check
python sync-3d.py
```

## Nur hier gepflegt

`index.html` (bis auf die Versionsnummern), `css/styles.css`, `server.js`, `manifest.json` und die übrigen Werte in `config.json`.

Braucht der 3D-Code aus `homeplan` neue HTML-Elemente oder Styles, müssen sie hier in `index.html` und `css/styles.css` von Hand ergänzt werden. Das macht das Skript nicht. Nach Änderungen an `css/styles.css` deren `?v=` in `index.html` erhöhen.

## Vorsicht

- Dieses Projekt nicht ins Hauptverzeichnis des Homey-Webservers laden; dort läuft `homeplan`.
- Die App steuert echte Geräte: beim Testen nichts schalten, außer der Nutzer will es.
- `config.json` und `local/` sind nicht in Git. Token und IP-Adressen nie ausgeben oder committen.
- Commit und Push nur, wenn der Nutzer darum bittet.
