# MayaHD for MediaPortal 1.39

Unofficial port of the **MayaHD** skin (Team Maya: joostzilla, ncoh, dlarge500) to
MediaPortal 1.39. The starting point is the last released version 1.7.0.0.

## Status

| Item | Value |
|---|---|
| Skin files | 2,306 (including media) |
| XML at audit | 479, 0 parse errors |
| Images | 1,771, none above 1920 px (texture limit) |
| Windows in the run | Basic Home and classic Home load, 0 type errors in the log |
| Package | `MayaHD-1.8.0.0-MP139.mpe1`, 97.4 MB, GUID `6c2951fd-0cb9-4d3d-b575-6992f429fe1c` |

## What changed since 1.7.0.0

- **Missing textures added:** 26 files taken from Titan, aMPed and Titanius
  (scrollbars, OSD buttons, weather graphics, music visualisation). Six names
  without a source were created as transparent placeholders; four of them are
  backgrounds and were filled with the skin background.
- **Font name fixed:** `<font>-</font>` in the OSD windows points to `font12`.
- **Package rebuilt:** description taken from the proven aMPed skeleton, file list
  indexed by MpeCore (`MpeIndex.exe`), UniqueFileList = 2,306 entries.
- **Verified in isolation:** installation writes 2,306 files, uninstallation
  returns to 0 files and removes the registration.

## Known limitations

- **Basic Home** stays empty in 1.39: only the background, the MENU tab and one
  unresolved plugin label (`#SleepControlCounter`) appear. The classic Home
  (`startbasichome = no`) is complete. The cause is not the skin port but the
  plugin dependencies of the tiles (Moving Pictures, MP-TVSeries, Fanart Handler,
  InfoService).
- Live TV, EPG and recordings are untested, because no TV service runs in the test
  client.

## Installation

Via the Extension Manager: **File -> Install package** and pick the `.mpe1`.
The extension list in MPE does not contain MayaHD, so there is no update path
through that list.

## Origin and rights

Original: MayaHD by Team Maya, published in the MediaPortal forum
(https://forum.team-mediaportal.com/forums/maya.520/) under GPL.
Graphics, themes and names belong to their respective authors. This port only
changes compatibility with MediaPortal 1.39 and missing file references.
