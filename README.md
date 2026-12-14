<p align="center">
  <img src="assets/banner.png" alt="Martel Hub – Director and Martel Overlays for iRacing + SimHub, by Martel Motorsports" width="100%">
</p>

<p align="center">
  <a href="../../releases"><img src="https://img.shields.io/badge/DOWNLOAD-MartelHubSetup.exe-F5CF25?style=for-the-badge&labelColor=16181D" alt="Download MartelHubSetup.exe"></a>
  <br>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/Bloodhound-06/martel-hub/total?label=downloads&color=2a2d35&style=flat-square" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/iRacing-SimHub-2a2d35?style=flat-square" alt="iRacing + SimHub">
  <img src="https://img.shields.io/badge/price-free-2a2d35?style=flat-square" alt="Free">
</p>

**Martel Hub** is one installer for Martel Motorsports' iRacing tools. Pick the parts you want – every part is separate,
updates itself, and can be removed on its own.

<p align="center"><img src="assets/hero.png" alt="All six Martel Overlays on screen during a race" width="100%"></p>

| | Part | What you get |
|---|---|---|
| 📊 | [**Martel Overlays**](#-martel-overlays) | Six SimHub overlays made for VSCA races: relative, standings, flags, weather, spotter and delta |
| 🎬 | [**Director**](#-director) | Records every session, live stream overlay for OBS, replay videos and a Race Control voice |
| 🧩 | [**iRacing Extra Properties**](#-install) | Optional, by Romainrob (not ours) – the relative uses it when it's there |

---

## 📊 Martel Overlays

Six overlays with VSCA's class colours (from VSCA's live timing page or a Joel Real Timing file).
Each has its own tab on the **Martel Overlays** page in SimHub, with a live preview, plus a **General** tab for opacity and class colours.

### VSCA Relative
<img src="assets/relative.png" alt="VSCA Relative" width="524" align="right">

- **Time to go** with a laps estimate, **class position** and places gained
- **INC** box: VSCA's rolling incidents (−1 for every 15 clean minutes) and when the next drive-through comes – or corners per incident
- **1–6 cars** ahead and behind: class position, number in class colour, team, iRating, car brand, PIT / BLUE flags and the **gap** to you
- Cars a lap up show in red, a lap down in blue
- Every column can be switched on or off

<br clear="right">

### VSCA Standings
<img src="assets/standings.png" alt="VSCA Standings" width="420" align="left">

- **Every class**, using VSCA's own classes (GTD PRO and GTD apart)
- **Your class:** the top 3 plus the cars around you
- **Other classes:** their top 1–10
- **Fastest lap** (purple for the class best), **average of the last 5 clean laps**, gap and interval
- Every column can be switched off

<br clear="left">

### VSCA Flag
<p align="center"><img src="assets/flags.png" alt="VSCA Flag in its three looks: banner, compact and digital flag" width="744"></p>

Pops up for every flag – green, yellow, full course yellow, blue (with who's behind and how close), white, chequered,
red, black, warning, repair and DQ. Three looks to choose from: **banner**, **compact** or a **digital flag** board, with a test button in settings.

### VSCA Weather &nbsp;·&nbsp; VSCA Delta
<table>
  <tr>
    <td width="40%"><img src="assets/weather.png" alt="VSCA Weather" width="100%"></td>
    <td width="60%"><img src="assets/delta.png" alt="VSCA Delta" width="100%"></td>
  </tr>
  <tr>
    <td valign="top"><b>Weather:</b> track and air temperature and how much they've changed since the start, track wetness, rain, and a wind arrow relative to your car. °C + km/h or °F + mph.</td>
    <td valign="top"><b>Delta:</b> live delta to your best lap, your optimal lap, the session best or your all-time PB (saved per car + track). Predicted lap, last / best / theoretical best / PB, and sector boxes (purple / green / live).</td>
  </tr>
</table>

### VSCA Spotter
<p align="center"><img src="assets/spotter.png" alt="VSCA Spotter showing three wide" width="720"></p>

Car left, car right, three wide and two cars on one side – from iRacing's spotter, as chevrons at the edges of your screen.
Choose red, amber or yellow, with or without the label and the fade.

---

## 🎬 Director
<sub>was Kerbside</sub>

<p align="center"><img src="assets/director-overlay.png" alt="Director's live stream overlay with a Race Control caption" width="100%"></p>

- **Records every session** you drive or spectate while SimHub runs. Races stay until you delete them; practice and qualifying go after a few days unless you keep them.
- **Live stream overlay** for OBS (browser source): timing tower, relative, inputs, fuel and flags.
- **Moments:** overtakes, battles, incidents, pit stops and your own marks – click one to jump to it in the iRacing replay.
- **Producer:** turn a replay into a race video – cuts, cameras, slow motion and the overlay, recorded in OBS as one video.
- **Race Control:** a voice that calls the start, cautions, flags, new leaders, the final lap and the winners, with captions on the overlay.

---

## 💾 Install

<img src="assets/installer.png" alt="The Martel Hub installer" width="400" align="right">

1. Install [SimHub](https://www.simhubdash.com/) if you don't have it.
2. Download **MartelHubSetup.exe** from the [releases](../../releases).
3. Close SimHub, run MartelHubSetup.exe, tick the parts you want and click **INSTALL**.
   - **"Windows protected your PC"?** Martel Hub isn't code-signed (it's free). Click **More info → Run anyway**.
   - Windows may ask for administrator rights once, to put the plugins in SimHub's folder.
4. Start SimHub and click **Yes** when it asks to enable the new plugins.
5. **Martel Overlays:** SimHub → Dash Studio → Overlays → switch on the ones you want.
   **Director:** open it from the Start menu.

**Want iRacing Extra Properties?** Tick it and the installer opens [Romainrob's download page](https://www.simhubdash.com/community-2/dashboard-templates/romainrobs-collection/).

**Coming from Kerbside?** Tick Director – your recordings and settings move over and Kerbside is removed.

<br clear="right">

### Updates
Each part updates itself. New versions come to the **beta** channel first; switch channel on any part's SimHub page (the setting is shared by all parts).

### Add or remove a part
- **Add:** open **Martel Hub** from the Start menu, tick the part, INSTALL.
- **Remove:** Windows Settings → Apps → Installed apps → **Director** or **Martel Overlays** → Uninstall. Only that part goes, and you choose whether to keep its settings. If SimHub is open, the part disappears when you close SimHub.
- **Martel Hub** itself has its own entry too – removing it keeps the parts you installed.

---

## Credits
- Race Control voice: Owen, made with [ElevenLabs](https://elevenlabs.io).
- Fonts: [Barlow Condensed](https://github.com/jpt/barlow) and [Inter](https://github.com/rsms/inter), both under the SIL Open Font License 1.1.
- Generative AI was used in the creation of Martel Hub, including the images on this page (drawn from the real overlay layouts with a made-up race).

<p align="center"><sub>by <b>Martel Motorsports</b></sub></p>
