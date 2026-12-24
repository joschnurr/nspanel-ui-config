# NSPanel UI Config – Hinweise für Claude Code

Home-Assistant-Integration (HACS) mit visuellem Editor für nspanel-lovelace-ui. Erzeugt YAML für das
AppDaemon-Backend (`apps.yaml`) und das eigenständige Backend (`panels.yaml`). Überblick: `README.md`.

## Befehle

    pip install pyyaml pytest
    pytest -q
    pytest -q tests/test_roundtrip.py     # eine Testdatei
    node --test tests/*.test.mjs          # Panel-Funktionen, Node 22

Eine Home-Assistant-Umgebung ist für die Tests nicht nötig. Die CI prüft zusätzlich mit Hassfest und HACS.

## Aufbau

Alles unter `custom_components/nspanel_ui_config/`:

- `schema.py`: Felder und Kartentypen, daraus baut das Panel seine Formulare.
- `importer.py`, `generator.py`, `panels_export.py`: YAML lesen und schreiben. Sie kommen mit PyYAML aus und
  importieren kein Home Assistant, das soll so bleiben.
- `http_api.py`, `backup.py`, `reload.py`, `live.py`: Schnittstelle, Sicherungen, Neuladen, Live-Ansicht.
- `www/panel/`: Editor als reines JavaScript ohne Build-Schritt.
- `tools/`: erzeugt Symbolnamen, Symbolregeln und Layouts aus dem Backend. Die erzeugten Dateien nicht von Hand ändern.

Mehr dazu: `docs/architecture.md`, `docs/entwicklung.md`, `docs/kapazitaet.md`.

## Regeln

- **Nachbilden, was Gerät und Backend wirklich tun**, nicht was gemeint war. Im Kommentar den Beleg nennen
  (Backend-Datei und Zeile oder Messung mit Datum).
- **Nichts verlieren:** Unbekannte Felder und Werte überstehen Import und Export. Vor dem Überschreiben entsteht
  eine Sicherung, beim eigenständigen Backend wird nur das eigene Panel ersetzt.
- Die Live-Ansicht liest nur mit und sendet nichts über MQTT.
- Texte der Integration in `strings.json`, `translations/de.json` und `translations/en.json` gemeinsam pflegen.
- Tests tragen sprechende deutsche Namen und nennen im Docstring den Fall, der sie nötig machte.
- **Das Repo ist öffentlich:** Beispiele erfinden, keine echten Entitäten, Adressen oder Tokens.
- Code-Kommentare, Commits und Doku auf Deutsch. Commits und CHANGELOG begründen in ganzen Sätzen, was war und warum.

## Veröffentlichung

Nur auf Ansage:

1. Version in `manifest.json` anheben und Abschnitt `## X.Y.Z – Datum` in `CHANGELOG.md`, im selben Commit
   (Betreff `vX.Y.Z - <Aussagesatz>`).
2. CI abwarten, erst danach Tag `vX.Y.Z` und GitHub-Release mit dem CHANGELOG-Abschnitt.
3. Das vorherige Release auf „Pre-release“ setzen.

Geänderten Python-Code lädt Home Assistant erst nach einem Neustart, Neuladen der Integration genügt nicht.
