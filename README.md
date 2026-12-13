# Pocket Night – Webseite

Offizielle Webseite der App **Pocket Night**: digitale Pokerchips für den Spieleabend mit Freunden.

🌐 **https://niklasjck.github.io/pocket-night-web/**

## Über die App

Pocket Night ersetzt die Pokerchips bei privaten Spielrunden. Jeder Spieler hat sein Handy als Chipstapel vor sich. Die echten Karten bleiben auf dem Tisch, oder die App teilt sie digital aus.

- Tisch eröffnen und per Rundencode oder QR-Code beitreten
- Setzen, Callen, Erhöhen und Folden per Wischgeste
- Pot, Blinds und Side-Pots werden automatisch berechnet
- Gewinner per Abstimmung am Tisch oder automatisch bei digitalen Karten
- Steigende Blinds, Nachladen, Pause und Split-Pot
- Verschiedene Designs für Chips, Tische und Kartenrückseiten
- 10 Sprachen

**Kein Echtgeld, keine Einsätze, keine Gewinne.** Kein Konto nötig, keine Werbung, kein Tracking.

## Inhalt dieses Repositorys

| Datei | Inhalt |
|---|---|
| `index.html` | Startseite |
| `impressum.html` | Impressum |
| `datenschutz.html` | Datenschutzerklärung (App und Webseite) |
| `style.css` | Gestaltung |
| `favicon.png`, `icon.png` | Symbole |

Die Seiten werden mit GitHub Pages direkt aus dem Branch `main` veröffentlicht.

## Seiten aktualisieren

Die Texte für Impressum und Datenschutz kommen aus dem Quellcode der App, damit in App und Webseite immer dieselben Angaben stehen. Ändern lassen sie sich deshalb nur dort, nicht in diesem Repository. Nach einer Änderung werden die Seiten im App-Projekt neu erzeugt:

```
node --no-warnings website/erzeugen.mjs
```

Danach werden die geänderten HTML-Dateien hier hochgeladen. Direkte Änderungen an den HTML-Dateien in diesem Repository werden beim nächsten Erzeugen überschrieben.

## Kontakt

Fragen, Fehlermeldungen und Anfragen zum Datenschutz: **pocket-night@web.de**

Weitere Angaben stehen im [Impressum](https://niklasjck.github.io/pocket-night-web/impressum.html).

© Pocket Night. Alle Rechte vorbehalten.
