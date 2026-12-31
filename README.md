# Garage bis Genie

Garage bis Genie ist ein Verwaltungsspiel für eine Person. Du gründest 2026 in einer Garage eine KI-Firma und führst sie zehn Spieljahre lang. Du stellst Menschen und KI-Agenten ein, trainierst Modelle, verkaufst Produkte und entscheidest, was gerade wichtiger ist: Tempo oder Sorgfalt.

Das Spiel ist auf Deutsch und kostenlos. Zum Spielen braucht es kein Internet und kein Konto. Es zeigt keine Werbung und sammelt keine Daten. Alle Firmen und Personen darin sind erfunden.

Hier liegen das fertige Spiel und die Dokumentation.

![Ein Loft mit zwölf Menschen und sieben Agenten, rechts das Forschungsteam](bilder/pc-1-team.png)

| Büro | Entscheidung | Konkurrenz |
|---|---|---|
| ![Das Loft auf dem Handy, darunter der nächste Schritt, Training, Quartalsziel und Kurs](bilder/handy-1-buero.png) | ![Eine Krise mit drei Antworten, an jeder stehen die Folgen](bilder/handy-2-entscheidung.png) | ![Liste der fünf Firmen mit Marktanteil und Leistung](bilder/handy-3-konkurrenz.png) |

![Der Campus, rechts die laufende und die nächsten Forschungen](bilder/pc-2-forschung.png)

## Installieren

Die Dateien der neuesten Version 1.1.0 findest du unter [Releases](../../releases).

### Linux

Alle drei Pakete enthalten dasselbe Spiel und sind für 64-Bit-Rechner mit Intel- oder AMD-Prozessor (x86_64). Wenn du unsicher bist, nimm unter Ubuntu, Debian und Linux Mint das deb-Paket.

**deb**

```sh
sudo apt install ./garage-bis-genie-1.1.0-amd64.deb
```

Danach steht das Spiel im Startmenü. Entfernen geht mit `sudo apt remove garage-bis-genie`.

**AppImage** (läuft ohne Installation)

```sh
chmod +x garage-bis-genie-1.1.0-x86_64.AppImage
./garage-bis-genie-1.1.0-x86_64.AppImage
```

**tar.gz** (entpacken und starten)

```sh
tar xzf garage-bis-genie-1.1.0-x64.tar.gz
./garage-bis-genie-1.1.0-x64/garage-bis-genie
```

Ubuntu ab 24.04 sperrt für AppImages die Schutzhülle (Sandbox), in der das Spiel läuft. Das AppImage zeigt dann einen Hinweis und startet nicht. Auch das tar.gz kann davon betroffen sein. Nimm dort das deb-Paket.

### Android

Die APK liegt unter [Releases](../../releases). So geht es:

1. Lade `garage-bis-genie-1.1.0.apk` auf dein Gerät.
2. Öffne die Datei. Android fragt beim ersten Mal, ob die App, mit der du sie öffnest, Apps installieren darf. Erlaube das. Danach kannst du die Erlaubnis wieder abschalten.
3. Tippe auf „Installieren“.

Die App braucht zwei Berechtigungen, beide nur für neue Versionen: Internet, um bei GitHub nachzusehen, und das Installieren von Apps. Vor jeder Installation fragt Android dich selbst. Hast du noch Version 1.0.0, installierst du die neue APK einfach darüber, die Spielstände bleiben. Entfernst du die App, sind auch die Spielstände weg. Sichere sie vorher als Datei.

## Neue Versionen

Ab 1.1.0 sieht das Spiel beim Start höchstens einmal am Tag bei GitHub nach. Gibt es etwas Neues, steht auf dem Startbildschirm und im Menü eine Zeile. Geladen wird erst, wenn du auf „Aktualisieren“ tippst, und deine Spielstände bleiben. In den Einstellungen kannst du „Nach neuen Versionen sehen“ abschalten oder mit „Jetzt nachsehen“ selbst fragen.

| Fassung | Was passiert |
|---|---|
| AppImage | Die Datei ersetzt sich selbst, danach tippst du auf „Neu starten“. Der Dateiname bleibt, auch wenn darin eine ältere Nummer steht. |
| deb | Das Paket landet in deinen Downloads und öffnet sich in der Paketverwaltung. Dort klickst du auf „Installieren“, danach im Spiel auf „Neu starten“. |
| tar.gz | „Zur Downloadseite“ öffnet die Releases. Lade und entpacke die neue Version von Hand. |
| Android (APK) | Android fragt, ob du die neue Version installieren willst. |

Jede neue Version ist unterschrieben. Passt die Unterschrift oder die Prüfsumme nicht, wird sie verworfen. Bei den Anfragen sieht GitHub deine IP-Adresse, mehr steht in der [Datenschutzerklärung](DATENSCHUTZ.md).

## Was du brauchst

| | Linux | Android |
|---|---|---|
| System | 64 Bit (x86_64) mit grafischer Oberfläche | Android 8.0 oder neuer |
| Speicherplatz | etwa 280 MB, als AppImage etwa 125 MB, zum Aktualisieren noch einmal so viel | etwa 10 MB, dazu die Spielstände |
| Bildschirm | Fenster ab 360 × 560 Pixel, bequem ab etwa 1280 × 800 | Hochformat |
| Sonstiges | nichts weiter | aktuelle „Android System WebView“ (kommt über Google Play) |

## Bedienung

Oben stehen Geld, Kunden und Vertrauen. Tippe auf eine Zahl, dann siehst du, woraus sie besteht. Unten, am PC rechts oben, wechselst du zwischen Firma, Labor, Team, Markt und Finanzen, darüber stehen „Start“ und das Tempo. Tippst du auf eine Zeile, öffnen sich die Einzelheiten. Der gelbe Knopf zeigt, was als Nächstes dran ist. Bei jeder Entscheidung hält das Spiel von selbst an.

Am PC geht das auch mit der Tastatur:

| Taste | Wirkung |
|---|---|
| Leertaste | Pause und weiter |
| 1, 2, 3 | Tempo 1×, 2×, 4× |
| Q, W, E, R, T | Firma, Labor, Team, Markt, Finanzen |
| Esc | Karte schließen, zurück |
| M | Menü |
| H | Hilfe |
| F11 | Vollbild an und aus |
| Strg und + / − / 0 | größer, kleiner, normale Größe |
| Strg und Q | Spiel beenden |

Vollbild und Beenden gibt es im Linux-Programm auch als Knöpfe, im Menü und auf dem Startbildschirm.

Unter Android schließt die Zurück-Taste die oberste Karte.

Gespeichert wird von selbst, auf drei Speicherplätzen. Sichere wichtige Partien ab und zu als Datei: Menü, dann „Spielstand sichern“.

Mehr steht in der [Spielanleitung](ANLEITUNG.md).

## Fehler melden

Öffne unter [Issues](../../issues) einen neuen Eintrag. Diese Angaben helfen:

- Version des Spiels (steht unten auf dem Startbildschirm) und dein System, zum Beispiel „Ubuntu 24.04, deb“ oder „Pixel 7, Android 15“
- was du getan hast, was passiert ist und was du erwartet hättest
- ein Bildschirmfoto, wenn etwas falsch aussieht
- wenn möglich die Sicherungsdatei des Spielstands

Einträge dort sind öffentlich. In der Sicherungsdatei stehen die Namen, die du für Firma und Modelle eingegeben hast, sonst nichts über dich.

## Weitere Dokumente

- [Spielanleitung](ANLEITUNG.md)
- [Änderungen](AENDERUNGEN.md)
- [Datenschutzerklärung](DATENSCHUTZ.md)
- [Lizenzhinweise zu fremden Bestandteilen](LIZENZHINWEISE.md), im Spiel unter „Einstellungen“
