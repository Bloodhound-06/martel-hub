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

<p align="center"><img src="assets/shot-installer.svg" alt="Martel Hub installer" width="80%"></p>

## The parts

| Part | What you get |
|---|---|
| [**Director**](#director-was-kerbside) | Race recording, live stream overlay, replay videos and Race Control |
| [**Martel Overlays**](#martel-overlays-was-vsca-overlays) | 6 SimHub overlays for VSCA: Relative, Standings, Flag, Weather, Spotter, Delta |
| [**iRacing Extra Properties**](#iracing-extra-properties-optional-not-ours) | Optional, not ours – the VSCA Relative uses it when it's there |

---

### Director (was Kerbside)
- **Records every session** you drive or spectate while SimHub is running. Races stay until you delete them; practice and qualifying go after a few days unless you keep them.
- **Live stream overlay** for OBS: timing tower, relative, fuel and inputs (browser source).
- **Moments**: overtakes, battles, incidents, pit stops and your own marks – click one to jump to it in the iRacing replay.
- **Producer**: make a race video from the replay – cuts, cameras, slow motion and overlay, recorded in OBS as one video.
- **Race Control**: a voice that calls the start, cautions, flags, new leaders, the final lap and the winners, with captions on the overlay.

<p align="center"><img src="assets/shot-director.svg" alt="Director program" width="80%"></p>
<p align="center"><img src="assets/shot-director-overlay.svg" alt="Director live stream overlay" width="80%"></p>

---

### Martel Overlays (was VSCA Overlays)
Six overlays made for VSCA, with VSCA's class colours (from VSCA's live timing page or a Joel Real Timing file).
Each one has its own tab on the **Martel Overlays** page in SimHub, with a preview, plus a **General** tab (opacity, class colours).

#### VSCA Relative
Time to go, class position + places gained, incidents + corners per incident. **INC** box with VSCA's rolling incidents
(−1 per 15 clean minutes) and when the next drive-through comes (10x, 15x, 20x …).
1–6 cars ahead and behind with class position, car number in class colour, team, iRating, car brand, flags and the
**gap** to your car. Every column can be switched on or off.

<p align="center"><img src="assets/shot-relative.svg" alt="VSCA Relative" width="80%"></p>

#### VSCA Standings
Every class (VSCA's classes, e.g. GTD PRO and GTD apart): your class's top 3 + the cars around you, 1–10 cars for the other
classes; fastest lap, average of the last 5 clean laps, gap and interval (each column can be switched off).

<p align="center"><img src="assets/shot-standings.svg" alt="VSCA Standings" width="80%"></p>

#### VSCA Flag
A flag pop-up in three looks – **banner**, **compact** or **digital flag** – picked in settings, with a test button.

<p align="center"><img src="assets/shot-flag.svg" alt="VSCA Flag" width="80%"></p>

#### VSCA Weather
Track and air temperature (and how much they've changed since the start), track wetness, rain and a wind arrow. Choose your units.

<p align="center"><img src="assets/shot-weather.svg" alt="VSCA Weather" width="80%"></p>

#### VSCA Spotter
Car left / car right from iRacing's spotter, as chevrons at the edges of the screen + a CAR LEFT / CAR RIGHT label.
Colour, label and fade can be changed.

<p align="center"><img src="assets/shot-spotter.svg" alt="VSCA Spotter" width="80%"></p>

#### VSCA Delta
Live delta to your best lap, optimal lap, the session best or your all-time PB (saved per car + track), predicted lap time,
last / best / theoretical best / PB, and sector boxes (purple / green / live).

<p align="center"><img src="assets/shot-delta.svg" alt="VSCA Delta" width="80%"></p>

#### Settings
<p align="center"><img src="assets/shot-settings.svg" alt="Martel Overlays settings page in SimHub" width="80%"></p>

---

### iRacing Extra Properties (optional, not ours)
The installer opens [Romainrob's download page](https://www.simhubdash.com/community-2/dashboard-templates/romainrobs-collection/). The VSCA Relative uses it when it's there.

## Install
1. Install [SimHub](https://www.simhubdash.com/) if you don't have it.
2. Download **MartelHubSetup.exe** from the [releases](../../releases).
3. Close SimHub, run MartelHubSetup.exe, tick the parts you want and click **INSTALL**.
   - Windows may show **"Windows protected your PC"**: Martel Hub isn't code-signed (it's free). Click **More info → Run anyway**.
   - Windows may ask for administrator rights once, to put the plugins into SimHub's folder.
4. Start SimHub and click **Yes** when it asks to enable the new plugin(s).
5. Director: open it from the Start menu. Martel Overlays: SimHub → Dash Studio → Overlays → switch on the ones you want.

Coming from **Kerbside**? Tick Director: your recordings and settings move over and Kerbside is removed.

New versions come to the **beta** channel first. Switch channel on a part's SimHub page (it's shared by all parts).

## Add or remove a part
- **Add**: open **Martel Hub** from the Start menu, tick the part, INSTALL.
- **Remove**: Windows Settings → Apps → Installed apps → **Director** / **Martel Overlays** → Uninstall. Only that part goes; you choose whether to keep its settings. If SimHub is open, the part disappears from SimHub when you close it.
- **Martel Hub** itself has its own entry too; removing it keeps the parts you installed.

## Credits
- Race Control voice: Owen, made with [ElevenLabs](https://elevenlabs.io).
- Fonts: [Barlow Condensed](https://github.com/jpt/barlow) and [Inter](https://github.com/rsms/inter), both under the SIL Open Font License 1.1.
- Generative AI was used in the creation of Martel Hub.

<p align="center"><sub>by <b>Martel Motorsports</b></sub></p>
