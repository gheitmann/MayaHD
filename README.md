# MayaHD for MediaPortal 1.39

Unofficial port of the **MayaHD** skin (Team Maya: joostzilla, ncoh, dlarge500) to
MediaPortal 1.39. Based on the last public release 1.7.0.0.

## Status

| Item | Value |
|---|---|
| Skin files | 2,306 (including media) |
| XML at audit | 479, 0 parse errors |
| Images | 1,771, none over 1920 px |
| Windows in run | Basic Home and classic Home load with functional menus, 0 type errors in log |
| Package | `MayaHD-1.8.0.3-MP139.mpe1`, 97.4 MB, GUID `6c2951fd-0cb9-4d3d-b575-6992f429fe1c` |

## Changes since 1.7.0.0

- 1.8.0.0: missing textures from Titan, aMPed and Titanius; fontname fix; package
  rebuilt with the MpeCore-indexed file list; isolated install/uninstall check.
- 1.8.0.3: clean-room `LegacyBasicHomePlugin.dll` (AnyCPU) and `MayaSkin.xml`
  config included; original BasicHome.xml restored and a plugin-driven 5-row
  carousel menu (from the config: Live TV, Series, Movies, Music, Pictures,
  Settings, Weather, Plugins) is populated by the plugin. Classic Home restored
  to the original MediaPortal menu. No static menu fallback.

## Known limits

- Live TV, EPG and recordings are not tested because the test client has no
  TV-Service.
- The classic Home still shows the optional SleepControl overlay label when that
  plugin is not installed/configured (`#SleepControlCounter`).

## Installation

Use the Extension Manager: **File -> Install package** and select the `.mpe1`.
MayaHD is not in the MPE extension list, so there is no update via that list.

## Origin and rights

Original: MayaHD by Team Maya, published in the MediaPortal forum
(https://forum.team-mediaportal.com/forums/maya.520/) under GPL.
Graphics, themes and names belong to their authors. This port only changes
MediaPortal 1.39 compatibility and broken skin references.
