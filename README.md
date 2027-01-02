# MayaHD for MediaPortal 1.39

## Original project

- Original repository: https://www.team-mediaportal.com/extensions/skins/widescreen/mayahd-skin
- Original author(s): Team Maya (Joost, Nico & Dennis)
- Licence: GNU General Public License (per the original extension listing).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Unofficial port of the **MayaHD** skin (Team Maya: joostzilla, ncoh, dlarge500) to
MediaPortal 1.39. Based on the last public release 1.7.0.0.

## Status

Latest package: `MayaHD-1.8.2.5-MP139.mpe1` (105,109,575 bytes); replaces the original MayaType fonts with bundled Selawik Light, Regular and Bold (SIL Open Font License 1.1, metric-compatible with Segoe UI). The extension installer registers the fonts automatically, so a fresh install no longer needs a manual font download. All `MayaType` family references in `fonts.xml` and the custom font presets are remapped to `Selawik Light` and `Selawik`. The Microsoft Segoe Media Center font files stay excluded because their EULA does not allow redistribution. `fonts.xml` keeps its 26 entries and the package manifest uses the `Default` file group and the standard Welcome / Install / Setup Complete wizard flow.

| Item | Value |
|---|---|
| Skin files | 2,306 (including media) |
| XML at audit | 479, 0 parse errors |
| Images | 1,771, none over 1920 px |
| Windows in run | Basic Home and classic Home load with functional menus, 0 type errors in log |
| Package | `MayaHD-1.8.2.5-MP139.mpe1`, 105,109,575 bytes, 2,689 files, GUID `6c2951fd-0cb9-4d3d-b575-6992f429fe1c` |
| SHA-256 | `007a405f89fcdb6b04bec32da767b27ed470580e6b67b6c3bb2516b597ef9049` |

## Changes in 1.8.2.5

- Replaces the MayaType fonts with Selawik Light, Regular and Bold
  (Microsoft, SIL Open Font License 1.1, metric-compatible with Segoe UI).
- The package installs the three font files into the Windows font directory
  through the extension installer (`CopyFont`) and includes the licence;
  `fonts.xml` and both custom font presets now reference `Selawik Light` and
  `Selawik`. No manual font installation is required.
- The original Microsoft Segoe Media Center font files are not redistributed.

## Plugin layout ownership (1.8.0.4)

- Ingested 374 missing plugin layout and media files from the plugin MPE1
  packages into `tree/skin/MayaHD` (500 payload entries for MayaHD: 25
  already present, 101 divergent existing files kept; largest sets from
  VeraControl, ClickfinderProgramGuide, Frustration, MySports, MyFilms,
  Trakt, MyHexxagon and MyVideoImporter).
- Adopted the plugins' invisible compatibility stub controls into the
  skin's own `movingpictures.xml` and `TVSeries.xml` (skin content
  unchanged).
- Rebuilt `MayaHD-1.8.0.4-MP139.mpe1` from the previous package manifest
  plus the 374 new entries; 0 duplicate destinations, 131 added XML files
  parse, 0 unresolved imports.
- Portable client check (x64 and x86, all plugin packages installed):
  56/56 plugin windows open, 0 skin errors. Plugin packages that still log
  missing control ids against MayaHD's own older layouts: FritzBox
  (`FritzManager.xml:4711`), MovingPictures (`movingpictures.xml:4,5,7,12,
  13,19,20`), MP-TVSeries (`TVSeries.xml:526`), MPEIPlugin
  (`myextensions2.xml:10,11`), MyEmulators (`myEmulators.xml:9`), MyFilms
  (`MyFilms.xml:8,22,2001-2003,2080`), MyPrograms (`myprograms.xml:5,50`),
  ShowTimes (`ShowTimesGUI.xml:34,51-53,55,56`), WorldClock
  (`WorldClock.xml:4-6`). Those plugin packages keep their own layouts
  until the MayaHD layouts define the controls.
- 1.8.0.5: the released package now installs the adopted compatibility stub
  layouts for `movingpictures.xml` and `TVSeries.xml` (1.8.0.4 still carried
  the pre-stub members); MovingPictures and MP-TVSeries no longer log missing
  control ids. P4 x64: 53/56 plugin windows open (same three pre-existing sweep
  failures MultiShortcut, MyMenu, Xtreme), 0 skin errors. Open conflicts now 7:
  FritzBox (`FritzManager.xml:4711`), MPEIPlugin (`myextensions2.xml:10,11`),
  MyEmulators (`myEmulators.xml:9`), MyFilms (`MyFilms.xml:8,22,2001-2003,2080`),
  MyPrograms (`myprograms.xml:5,50`), ShowTimes
  (`ShowTimesGUI.xml:34,51-53,55,56`), WorldClock (`WorldClock.xml:4-6`).
- 1.8.0.6: `FritzManager.xml` carries the FritzBox Feed label control (id 4711,
  property `headerLabel`) from the FritzBox plugin's MayaHD layout; FritzBox no
  longer logs a missing control id. P4 sweep after standalone install into both
  portable clients: FritzBox window 464554871 opens on x64 and x86, 0 missing
  controls, 0 skin errors. Open conflicts now 6: MPEIPlugin, MyEmulators,
  MyFilms, MyPrograms, ShowTimes, WorldClock.
- 1.8.2.4: BasicHome overlay: rows 8501-8505 pin up/down/right focus to the middle row 8503, use `Segoe Light32` (MayaType Light) instead of `font32`, left arrow opens the exit/sleep column again (and its buttons return to 8503); the plugin ignores mouse clicks (`ACTION_MOUSE_CLICK`) for selection and queues GUI callbacks without waiting so a shutdown does not block a timer thread. `fonts.xml` keeps its font count at 26: eight duplicate alias entries (`font2`, `font12bold`, `AvalonLight12`, `AvalonLight20`, `TitanLight12`, `mediastream12tcb`, `mediastream16`, `dingbats`) had exactly the same family, height and style as an existing entry and are merged into it (172 references in 54 skin files rewritten). The MediaPortal font engine holds 30 fonts; with 34 entries five fonts (`Segoe Light22`, `Light26`, `Light32`, `Light36`, `Light40`) were past its limit and drew no text.
- 1.8.2.3: MPEIPlugin compatibility stub controls added to the Extensions layouts where the skin's older layout lacked the bound control ids (myextensions2.xml 9/10/11, myextensions2settings.xml 3, myextensions2info.xml 9); P4 sweep after standalone install into both portable clients: MPEIPlugin window 801 opens on all 21 complete skins x64 and x86 with 0 missing controls, 0 skin errors.
- 1.8.0.8: `myprograms.xml` adapted to the 1.39 MyPrograms layout contract: View-As is a menubutton (control 2), Switch View moves to the views menubutton (control 5), Refresh becomes control 4, the window imports the skin's own `common.facade.pictures.xml` facade (control 50, the window had no facade) and carries the invisible sort button stub (control 3). MyPrograms no longer logs missing control ids, button type conversion errors or the page load exception for MayaHD. P4 sweep after standalone install into both portable clients: MyPrograms window 3 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors.
- 1.8.0.7: `myEmulators.xml` carries the invisible MyEmulators compatibility stub
  control 9 (`headerText`) from the plugin layout; MyEmulators no longer logs a
  missing control id. P4 sweep after standalone install into both portable
  clients: MyEmulators window 50910 opens on x64 and x86, 0 missing controls,
  0 skin errors. Open conflicts now 5: MPEIPlugin, MyFilms, MyPrograms,
  ShowTimes, WorldClock.
- Standalone install removes 18 baseline files no skin package provides:
  8 MyTorrents universal media files (plugin-local), `SkinInfo.xml` /
  `MySkinInfo.xml` (Xtreme) and the 8 `MyTorrents-MayaHD-original-screens/`
  files replaced by 6 top-level `MP-MyTorrents_*.xml` layouts.

## Changes since 1.7.0.0

- 1.8.0.0: missing textures from Titan, aMPed and Titanius; fontname fix; package
  rebuilt with the MpeCore-indexed file list; isolated install/uninstall check.
- 1.8.0.3: clean-room `LegacyBasicHomePlugin.dll` (AnyCPU) and `MayaSkin.xml`
  config included; original BasicHome.xml restored and a plugin-driven 5-row
  carousel menu (from the config: Live TV, Series, Movies, Music, Pictures,
  Settings, Weather, Plugins) is populated by the plugin. Classic Home restored
  to the original MediaPortal menu. No static menu fallback.
- 1.8.0.4: plugin-owned layouts and media ingested into the skin package.
- 1.8.0.5: released package refreshed to install the adopted plugin compatibility stubs.
- 1.8.0.6: `FritzManager.xml` carries the FritzBox Feed label control (4711) from the plugin layout.
- 1.8.0.8: `myprograms.xml` adapted to the 1.39 MyPrograms layout contract (menubutton controls 2 and 5, refresh control 4, sort button stub 3, `common.facade.pictures.xml` facade import).
- 1.8.0.7: `myEmulators.xml` carries the invisible MyEmulators compatibility stub control 9 (`headerText`) from the plugin layout.

## Known limits

- Live TV, EPG and recordings are not tested because the test client has no
  TV-Service.
- The classic Home still shows the optional SleepControl overlay label when that
  plugin is not installed/configured (`#SleepControlCounter`).

## Installation

Use the Extension Manager: **File -> Install package** and select the `.mpe1`.
MayaHD is not in the MPE extension list, so there is no update via that list.

### Fonts

The package ships three Selawik faces as a drop-in replacement for the
original MayaType fonts:

| Skin font family | Replacement | File |
|---|---|---|
| `MayaType Light` | `Selawik Light` | `selawik-light.ttf` |
| `MayaType UI` | `Selawik` | `selawik-regular.ttf` |
| `MayaType UI TVG` | `Selawik` | `selawik-regular.ttf` |

Selawik is by Microsoft under the SIL Open Font License 1.1 and is
metric-compatible with Segoe UI. The licence text ships as `tree/fonts/OFL.txt`
and is installed as `%Skin%\MayaHD\OFL.txt`. The package installs the three
font files into the Windows font directory through the extension installer
(`CopyFont`), so no manual installation is needed; restart MediaPortal after
installing the package.

The original MayaType fonts (`mayatypelight.ttf`, `mayatypeui.ttf` and
`mayatypeuitvg.ttf`) are Microsoft Segoe Media Center files. Their EULA
allows use with the product they came with but does not permit redistribution
inside a skin package, so they remain excluded. Users who prefer the exact
original look can still install them manually from the MayaHD Fonts wiki page:
<https://www.team-mediaportal.com/wiki/display/MediaPortal1/MayaHD+Fonts>

## Origin and rights

Original: MayaHD by Team Maya, published in the MediaPortal forum
(https://forum.team-mediaportal.com/forums/maya.520/) under GPL.
Graphics, themes and names belong to their authors. This port only changes
MediaPortal 1.39 compatibility and broken skin references.

## ShowTimes layout (1.8.1.0)

The skin now owns the ShowTimes layout: `tree/skin/MayaHD/ShowTimesGUI.xml` carries the per-skin layout ShowTimes 1.5.19 shipped, moved into the skin package. The older skin layout lacked the controls the plugin binds (listcontrol 50, headerLabel 51, detailsText 52, statusLabel 53, posterImage 55, fanartImage 56). ShowTimes 1.5.20 no longer ships skin files.

Package 1.8.1.0 rebuilt with the new layout (same payload file set). P4 sweep after standalone install into both portable clients: ShowTimes window 7111992 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-showtimes-fix-x64.log, logs/sweep-showtimes-fix-x86.log).

## MyFilms layout (1.8.1.1)

The skin carries the controls the MyFilms plugin binds (MyFilmsGUI.MyFilms [SkinControl] ids): `tree/skin/MayaHD/MyFilms.xml` now has invisible compatibility stubs for the bound ids the layout lacked (BtnGlobalUpdates 8, loadingImage 22, logos 2001, 2002, 2003, m_SearchAnimation 2080). The stubs are 1x1 at -10,-10, visible no; no design changes. MyFilms 6.1.5.1 no longer ships skin files.

Package 1.8.1.1 rebuilt with the replaced layout member(s) (tree/skin/MayaHD/MyFilms.xml); bytes otherwise identical to the previous package. P4 sweep after standalone install into both portable clients: MyFilms window 7986 opens on x64 and x86, 0 missing controls, 0 skin errors; no MyFilms layout or control type errors in MediaPortal.log (logs/sweep-myfilms-final-x64.log, logs/sweep-myfilms-final-x86.log).

## WorldPlaces layout (1.8.1.2)

WorldPlaces 2.1.22 no longer installs skin files; the skin owns its WorldPlaces layouts. `tree/skin/MayaHD/WorldPlaces.xml` now carry WorldPlaces 2.1.22 layouts from the plugin repository Skins/MayaHD: status label id 8, list facade view, map image id 51 (#WorldPlaces.LocationItemMapImage), zoom button id 5 (#WorldPlaces.TranslationZoomMap), overlay #WorldPlaces.OverlayImage/#WorldPlaces.OverlayFooter.

Package 1.8.1.2 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: WorldPlaces window 7981 opens on all 21 selectable skins x64 and x86, 0 missing controls, 0 skin errors (logs/sweep-wp-fix-x64.log, logs/sweep-wp-fix-x86.log).

## WorldClock layout (1.8.1.3)

WorldClock 2.0.4 no longer installs skin files; the skin owns its WorldClock layout. `tree/skin/MayaHD/WorldClock.xml` now carry the invisible compatibility stub controls for the WorldClock plugin's [SkinControl] bindings (4 headerLabel, 5 footerLabel, 6 profileLabel).

Package 1.8.1.3 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep after tree sync and after standalone install in both portable clients: WorldClock window 7978 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-worldclock-fix-x64.log, -x86.log, logs/sweep-worldclock-final-x64.log, -x86.log).

## MediaPortal 1.39 UI plugin layouts (1.8.1.4)

PowerControl.xml now carries the PowerControl 1.0.3 layout; they are the plugin projects' existing 1.39 per-skin layouts, the legacy layouts belonged to the discontinued upstream VolumeControl/PowerControl/ScreenControl/BingImage plugins (old window ids 7971/7983/7975/7974); the 1.39 plugin projects generated per-skin layouts for all maintained skins, the same layouts the other skins already carry. 

Package 1.8.1.4 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep after standalone install in both portable clients: VolumeControl (3362), PowerControl (3361), ScreenControl (3359), BingImage (3356) and MailTip (7970) windows open on the 8 rebuilt skins x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-ui133-x64.log, logs/sweep-ui133-x86.log, logs/sweep-ui133-amped-mailtip-x64.log).

## MyFilms detail layout compatibility (1.8.1.5)

MyFilms 6.1.5.1 no longer installs skin files; the skin owns its MyFilms layouts. `MyFilmsDetail.xml`, `MyFilmsDialogRating.xml` now carry the invisible MyFilms compatibility stubs the plugin binds ([SkinControl] fields of MyFilmsDetail / MyFilmsDialogSetRating: facadePersons 50, facadeMovieThumbs 51, ImgMovieThumbsDir 1002, dummyFacadeMovieThumbsAvailable 45, BtnMaj/BtnFirst/BtnLast 107/106/105, BtnTraktMenu 110, ImgDetFilm/ImgDetFilm2 2024/2023, ImgID2001/2002/2003/2012, ImgDD 2072, m_SearchAnimation 2080, ImgFanart/ImgFanartDir 1000/1001; rating dialog LblRating 5) and the rating heading (id 2) is a fadelabel like the plugin's own layout. Stubs are 1x1 at -10,-10 with `visible no`; no design changes. 

Package 1.8.1.5 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: MyFilmsDetail window 7987 and MyFilmsDialogRating window 7988 open on all 21 selectable skins x64 and x86, 0 missing controls, 0 type errors, 0 skin errors (logs/sweep-myfilms-detail-x64.log, logs/sweep-myfilms-detail-x86.log).

## MediaPortal 1.39 plugin layout fixes (1.8.1.6)

Round-2 plugin layout fixes for MediaPortal 1.39: `pcm_20.png`, `SleepControl.xml`, `common.overlay.xml`, `common.window.background.xml`, `mpNZB.xml`. Control types in the plugin-owned [SkinControl] layouts match the classes the plugins cast to, missing textures are shipped by the skin, SleepControl (window 3360) and HTPCInfoSummary carry the controls the plugins bind.

Package 1.8.1.6 rebuilt with the replaced/added payload members; bytes otherwise identical to the previous package. Retested in both portable clients after the round-2 fixes; see mp-tools/final-verification for the per-case evidence.

## MailTip footer buttons (1.8.2.0)

`MailTip.xml`: the five footer buttons (control ids 2, 3, 4, 5, 9) are wider so "Loeschen/Papierkorb", "Alle loeschen", "Anhaenge speichern" and "Synchronisieren" are no longer clipped.

Package 1.8.2.0 rebuilt with the replaced layout member; bytes otherwise identical to the previous package.

## MediaPortal 1.39 REVIEW baseline fixes (1.8.2.1)

MediaPortal 1.39 skin layout fix.

* Add `SkinInfo.xml` (window 7982, MediaPortal.Plugins.mySkinInfo.GUISkinInfo) with the contract controls 0, 1, 2 and 3 (skin info page with Back control). The skin previously had no layout for window 7982, so the plugin window fell back to the missing-skin-file screen.
* Package 1.8.2.1 rebuilt with the added payload member; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86); the SkinInfo window opens with the skin info page and Escape returns to Basic Home.

## MediaPortal 1.39 REVIEW baseline fixes (1.8.2.2)

MediaPortal 1.39 skin fixes.

* TVSeries.facade*.xml: facade Right navigation now targets the hidden menu control 2 (was self-referencing control 50).
* Package 1.8.2.2 rebuilt with the replaced/added payload members; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86).
