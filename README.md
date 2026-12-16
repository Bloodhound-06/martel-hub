<p align="center">
  <img src="assets/banner.png" alt="Trackside Hub – Trackside Director and Trackside Overlays for iRacing + SimHub, by Martel Motorsports" width="100%">
</p>

<p align="center">
  <a href="../../releases"><img src="https://img.shields.io/badge/DOWNLOAD-TracksideSetup.exe-E5322D?style=for-the-badge&labelColor=16181D" alt="Download TracksideSetup.exe"></a>
  <br>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/Bloodhound-06/trackside-hub/total?label=downloads&color=2a2d35&style=flat-square" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/iRacing-SimHub-2a2d35?style=flat-square" alt="iRacing + SimHub">
  <img src="https://img.shields.io/badge/price-free-2a2d35?style=flat-square" alt="Free">
</p>

**Trackside Hub** is one installer for Martel Motorsports' iRacing tools. Pick the parts you want – every part is separate,
updates itself, and can be removed on its own.

<p align="center"><img src="assets/hero.png" alt="Trackside Hub: Trackside Overlays during a race, Trackside Director's stream overlay and the installer" width="100%"></p>

| | Part | What you get |
|---|---|---|
| 📊 | [**Trackside Overlays**](#-trackside-overlays) | Eight SimHub overlays: relative, standings, flags, weather, spotter, delta, inputs and fuel with a pit window |
| 🎬 | [**Trackside Director**](#-trackside-director) | Records every session, live stream overlay for OBS, replay videos and a Race Control voice |
| 🧩 | [**iRacing Extra Properties**](#-install) | Optional, by Romainrob (not ours) – the relative uses it when it's there |

---

## 📊 Trackside Overlays

Eight overlays in one look, with class colours from iRacing – or your league's own classes (from its live timing page or a Joel Real Timing file).
Each has its own tab on the **Trackside Overlays** page in SimHub, with a live preview, plus a **General** tab for opacity and class colours.

### Trackside Relative
<img src="assets/relative.png" alt="Trackside Relative" width="524" align="right">

- **Time to go** with a laps estimate, **class position** and places gained
- **INC** box: corners per incident – or a rolling count (−1 for every 15 clean minutes) and when the next drive-through comes
- **1–6 cars** ahead and behind: class position, number in class colour, team, iRating, car brand, PIT / BLUE flags and the **gap** to you
- Cars a lap up show in red, a lap down in blue
- Every column can be switched on or off

<br clear="right">

### Trackside Standings
<img src="assets/standings.png" alt="Trackside Standings" width="420" align="left">

- **Every class** – iRacing's, or your league's own (e.g. GTD PRO and GTD apart)
- **Your class:** the top 3 plus the cars around you
- **Other classes:** their top 1–10
- **Fastest lap** (purple for the class best), **average of the last 5 clean laps**, gap and interval
- Every column can be switched off

<br clear="left">

### Trackside Flag
<p align="center"><img src="assets/flags.png" alt="Trackside Flag in its three looks: banner, compact and digital flag" width="744"></p>

Pops up for every flag – green, yellow, full course yellow, blue (with who's behind and how close), white, chequered,
red, black, warning, repair and DQ. Three looks to choose from: **banner**, **compact** or a **digital flag** board, with a test button in settings.

### Trackside Weather &nbsp;·&nbsp; Trackside Delta
<table>
  <tr>
    <td width="40%"><img src="assets/weather.png" alt="Trackside Weather" width="100%"></td>
    <td width="60%"><img src="assets/delta.png" alt="Trackside Delta" width="100%"></td>
  </tr>
  <tr>
    <td valign="top"><b>Weather:</b> track and air temperature and how much they've changed since the start, track wetness, rain, and a wind arrow relative to your car. °C + km/h or °F + mph.</td>
    <td valign="top"><b>Delta:</b> live delta to your best lap, your optimal lap, the session best or your all-time PB (saved per car + track). Predicted lap, last / best / theoretical best / PB, and sector boxes (purple / green / live).</td>
  </tr>
</table>

### Trackside Spotter
<p align="center"><img src="assets/spotter.png" alt="Trackside Spotter showing three wide" width="720"></p>

Car left, car right, three wide and two cars on one side – from iRacing's spotter, as chevrons at the edges of your screen.
Choose red, amber or yellow, with or without the label and the fade.

### Trackside Inputs &nbsp;·&nbsp; Trackside Fuel
- **Inputs:** throttle, brake, clutch and steering traces over the last 4, 8 or 12 seconds, ABS marks, live pedal bars, gear and speed.
- **Fuel:** fuel per lap from your own clean laps (remembered per car + track), laps to the flag, fuel to finish, what to add at the stop,
  the save target to skip a stop and a pit-menu check – plus a **pit window** (the laps you can box on and still finish) and where you'd
  **rejoin** if you boxed this lap, using the pit loss measured on your own stops.

---

## 🎬 Trackside Director
<sub>was Kerbside, then Director</sub>

<p align="center"><img src="assets/director-overlay.png" alt="Trackside Director's stream overlay with a Race Control caption" width="100%"></p>

- **Records every session** you drive or spectate while SimHub runs. Races stay until you delete them; practice and qualifying go after a few days unless you keep them.
- **Live stream overlay** for OBS (browser source) in the Trackside look: standings, relative, inputs, fuel and flags.
- **Moments:** overtakes, battles, incidents, pit stops and your own marks – click one to jump to it in the iRacing replay.
- **Producer:** turn a replay into a race video – cuts, cameras, slow motion and the overlay, recorded in OBS as one video.
- **Race Control:** a voice that calls the start, cautions, flags, new leaders, the final lap and the winners, with captions on the overlay.

---

## 💾 Install

<img src="assets/installer.png" alt="The Trackside Hub installer" width="400" align="right">

1. Install [SimHub](https://www.simhubdash.com/) if you don't have it.
2. Download **TracksideSetup.exe** from the [releases](../../releases).
3. Close SimHub, run TracksideSetup.exe, tick the parts you want and click **INSTALL**.
   - **"Windows protected your PC"?** Trackside Hub isn't code-signed (it's free). Click **More info → Run anyway**.
   - Windows may ask for administrator rights once, to put the plugins in SimHub's folder.
4. Start SimHub and click **Yes** when it asks to enable the new plugins.
5. **Trackside Overlays:** SimHub → Dash Studio → Overlays → switch on the ones you want.
   **Trackside Director:** open it from the Start menu.

**Want iRacing Extra Properties?** Tick it and the installer opens [Romainrob's download page](https://www.simhubdash.com/community-2/dashboard-templates/romainrobs-collection/).

**Had Martel Hub?** Run TracksideSetup.exe – it finds Director and Martel Overlays, moves your recordings, settings, PBs and fuel data over and removes the old versions. Switch the Trackside overlays on again in Dash Studio (their names changed).

**Coming from Kerbside?** Tick Trackside Director – your recordings and settings move over and Kerbside is removed.

<br clear="right">

### Updates
Each part updates itself. New versions come to the **beta** channel first; switch channel on any part's SimHub page (the setting is shared by all parts).

### Add or remove a part
- **Add:** open **Trackside Hub** from the Start menu, tick the part, INSTALL.
- **Remove:** Windows Settings → Apps → Installed apps → **Trackside Director** or **Trackside Overlays** → Uninstall. Only that part goes, and you choose whether to keep its settings. If SimHub is open, the part disappears when you close SimHub.
- **Trackside Hub** itself has its own entry too – removing it keeps the parts you installed.

---

## Credits
- Race Control voice: Owen, made with [ElevenLabs](https://elevenlabs.io).
- Fonts: [Barlow Condensed](https://github.com/jpt/barlow) and [Inter](https://github.com/rsms/inter), both under the SIL Open Font License 1.1.
- Generative AI was used in the creation of Trackside Hub, including the images on this page (drawn from the real overlay layouts with a made-up race).

<p align="center"><sub>by <b>Martel Motorsports</b></sub></p>
