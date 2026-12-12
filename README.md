# MayaHD für MediaPortal 1.39

Inoffizieller Port des Skins **MayaHD** (Team Maya: joostzilla, ncoh, dlarge500) auf
MediaPortal 1.39. Ausgangspunkt ist die letzte veröffentlichte Fassung 1.7.0.0.

## Stand

| Punkt | Wert |
|---|---|
| Skin-Dateien | 2.306 (inkl. Media) |
| XML beim Audit | 479, 0 Parse-Fehler |
| Bilder | 1.771, keines über 1920 px (Texturgrenze) |
| Fenster im Lauf | Basic Home und klassisches Home laden, 0 Typfehler im Log |
| Paket | `MayaHD-1.8.0.0-MP139.mpe1`, 97,4 MB, GUID `6c2951fd-0cb9-4d3d-b575-6992f429fe1c` |

## Was seit 1.7.0.0 gemacht wurde

- **Fehlende Texturen ergänzt:** 26 Dateien aus Titan, aMPed und Titanius übernommen
  (Scrollbars, OSD-Buttons, Wetter-Grafiken, Musik-Visualisierung). 6 Namen ohne
  Quelle wurden als transparente Platzhalter angelegt, vier davon sind Hintergründe
  und wurden mit dem Skin-Hintergrund gefüllt.
- **Fontname korrigiert:** `<font>-</font>` in den OSD-Fenstern zeigt auf `font12`.
- **Paket neu gebaut:** Beschreibung aus dem bewährten aMPed-Skelett, Dateiliste von
  MpeCore (`MpeIndex.exe`) indexiert, UniqueFileList = 2.306 Einträge.
- **Isoliert geprüft:** Installation schreibt 2.306 Dateien, Deinstallation räumt
  auf 0 Dateien zurück, Registrierung wird entfernt.

## Bekannte Grenzen

- Das **Basic Home** bleibt in 1.39 leer: es erscheinen nur Hintergrund, MENU-Tab
  und ein nicht aufgelöstes Plugin-Label (`#SleepControlCounter`). Das klassische
  Home (`startbasichome = no`) ist vollständig. Ursache ist nicht der Skin-Port,
  sondern die Plugin-Abhängigkeiten der Kacheln (Moving Pictures, MP-TVSeries,
  Fanart Handler, InfoService).
- Live-TV, EPG und Aufnahmen sind ungetestet, weil im Testclient kein TV-Service läuft.

## Installation

Über den Extension Manager: **File → Install package** und die `.mpe1` wählen.
Die Erweiterungsliste im MPE führt MayaHD nicht, ein Update aus der Liste gibt es
deshalb nicht.

## Herkunft und Rechte

Original: MayaHD von Team Maya, veröffentlicht im MediaPortal-Forum
(https://forum.team-mediaportal.com/forums/maya.520/) unter GPL.
Grafiken, Themes und Namen gehören den jeweiligen Autoren. Dieser Port ändert nur
die Kompatibilität zu MediaPortal 1.39 sowie fehlende Dateiverweise.
