<p align="center">
  <img src="assets/banner.png" alt="Martel Hub – Martel Motorsports tools for iRacing" width="100%">
</p>

<p align="center">
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/Bloodhound-06/martel-hub/total?label=downloads&color=2a2d35&style=flat-square" alt="Downloads"></a>
</p>

<p align="center">
  <a href="../../releases"><b>Download MartelHubSetup.exe</b></a> (it's attached to every release)
</p>

---

**Martel Hub** installs Martel Motorsports' tools for iRacing + SimHub. Pick the parts you want. Every part is separate:
install one or all, add one later, remove one on its own. Each part keeps itself up to date.

## The parts

### Director (was Kerbside)
- **Records every session** you drive or spectate while SimHub is running. Races stay until you delete them; practice and qualifying go after a few days unless you keep them.
- **Live stream overlay** for OBS: timing tower, relative, fuel and inputs (browser source).
- **Moments**: overtakes, battles, incidents, pit stops and your own marks – click one to jump to it in the iRacing replay.
- **Producer**: make a race video from the replay – cuts, cameras, slow motion and overlay, recorded in OBS as one video.
- **Race Control**: a voice that calls the start, cautions, flags, new leaders, the final lap and the winners, with captions on the overlay.

### VSCA Overlays
- **VSCA Relative**: time to go, class position + places gained, incidents + corners per incident; the 4 cars ahead and behind with class position, car number in class colour, team, iRating, car brand and flags.
- **VSCA Standings**: every class (VSCA's classes, e.g. GTD PRO and GTD apart): your class's top 3 + the cars around you, the other classes' top 6; fastest lap, average of the last 5 clean laps, gap and interval (each column can be switched off).
- Class colours from VSCA's live timing page or a Joel Real Timing file, opacity slider.

### iRacing Extra Properties (optional, not ours)
The installer opens [Romainrob's download page](https://www.simhubdash.com/community-2/dashboard-templates/romainrobs-collection/). The VSCA Relative uses it when it's there.

## Install
1. Install [SimHub](https://www.simhubdash.com/) if you don't have it.
2. Download **MartelHubSetup.exe** from the [releases](../../releases).
3. Close SimHub, run MartelHubSetup.exe, tick the parts you want and click **INSTALL**.
   - Windows may show **"Windows protected your PC"**: Martel Hub isn't code-signed (it's free). Click **More info → Run anyway**.
   - Windows may ask for administrator rights once, to put the plugins into SimHub's folder.
4. Start SimHub and click **Yes** when it asks to enable the new plugin(s).
5. Director: open it from the Start menu. VSCA Overlays: SimHub → Dash Studio → Overlays → switch them on.

Coming from **Kerbside**? Tick Director: your recordings and settings move over and Kerbside is removed.

New versions come to the **beta** channel first. Switch channel on a part's SimHub page (it's shared by all parts).

## Add or remove a part
- **Add**: open **Martel Hub** from the Start menu, tick the part, INSTALL.
- **Remove**: Windows Settings → Apps → Installed apps → **Director** / **VSCA Overlays** → Uninstall. Only that part goes; you choose whether to keep its settings. If SimHub is open, the part disappears from SimHub when you close it.
- **Martel Hub** itself has its own entry too; removing it keeps the parts you installed.

## Credits
- Race Control voice: Owen, made with [ElevenLabs](https://elevenlabs.io).
- Fonts: [Barlow Condensed](https://github.com/jpt/barlow) and [Inter](https://github.com/rsms/inter), both under the SIL Open Font License 1.1.
- Generative AI was used in the creation of Martel Hub.

<p align="center"><sub>by <b>Martel Motorsports</b></sub></p>
