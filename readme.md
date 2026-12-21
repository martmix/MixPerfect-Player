
<div align="center">

<img src="assets/app-icon.png" alt="MixPerfect Player icon" width="96" height="96">

# MixPerfect Player

**Free semi-automatic DJ player for Windows & Linux**

Mix your tracks with precision using manually set markers, beat matching and flexible transition rules — while you keep full creative control.

[![Latest release](https://img.shields.io/github/v/release/martmix/MixPerfect-Player?label=latest%20release&color=6c5ce7)](https://github.com/martmix/MixPerfect-Player/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-2d3436)](#-download)
[![License](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-00b894)](https://github.com/martmix/MixPerfect-Player/blob/main/LICENSE)
[![Made with PureBasic](https://img.shields.io/badge/made%20with-PureBasic-f39c12)](https://www.purebasic.com/)

<img src="https://github.com/martmix/MixPerfect-Player/blob/main/assets/sreenshots/mixperfectplayer7.webp" alt="MixPerfect Player screenshot" width="920">

</div>

---

## ✨ Why MixPerfect Player?

Manual markers + smart engine = precise transitions that respect the musical structure. The app mixes tracks without large pitch shifts and gives you fine-grained control to shape every transition. Ideal for background music, parties and web radio.

- 🎯 **Accurate mix points** — a database of manually set mix markers for every track.
- 🔁 **Loops and skip markers** — create short, concise mixes and custom song lengths.
- 🎚️ **Beat matching** — optional gain control and beat filters to avoid clashing elements.
- 📋 **Flexible playlist rules** — filter by BPM, genre, label, artist, year or country.
- ♾️ **Infinite mode** — continuous playback, great for web radio.

---

## 🎛️ Core Features

### Transitions
- Beat matching with minimal pitch artifacts.
- Include or exclude **beats, basslines, vocals and melodies** in transitions for smooth, harmonious mixes.
- **Intro & break markers** (32-beat default), **loops** and **beat-correction markers** for older recordings.
- *Beat Sync Test* to check and perfect your markers.

### Playlists & Library
- Random playlists, custom playlists and **infinite mode** (great for web radio).
- Up to **999 tracks** per playlist; save or export playlists and mixes to audio files.
- **Files panel** shows the BPM of each track to help build smooth tempo progressions.
- **Duplicate detection** prevents adding the same track twice.

### Workflow
- Built-in **documentation** and **keyboard shortcuts** for fast editing.
- Export mixes to MP3, WAV, FLAC, MP4 and more.
- Supports **all common sample rates** (44.1 kHz, 48 kHz, 96 kHz and higher).

### Supported audio formats
`mp1` · `mp2` · `mp3` · `ogg` · `wav` · `aiff` · `aac` · `adts` · `m4a` · `mp4` · `flac` · `opus` · `wma`

---

## 🚀 Get Started in 4 Steps

1. **Install & open** MixPerfect Player.
2. Set your **music folder** in *Settings* and import files.
3. Add **mix markers** in the Database (intro & break).
4. Create a **playlist** and press **Play** — enjoy seamless mixes.

---

## ⬇️ Download

| Platform | Requirements | Download |
| :--- | :--- | :--- |
| 🪟 **Windows** | Windows 7 or higher (64-bit) | [mixperfectplayer-windows.zip](https://github.com/martmix/MixPerfect-Player/releases/latest) |
| 🐧 **Linux** | 64-bit with GTK desktop environment | [mixperfectplayer-linux.tar.xz](https://github.com/martmix/MixPerfect-Player/releases/latest) |

> **Portable app.** Extract the downloaded file to any folder and run the executable. No installation wizard and no administrator rights required.

> ⚠️ **Antivirus warning?** Some antivirus tools give a false positive. You can verify the file with [VirusTotal](https://www.virustotal.com/).

> 🐧 **Linux:** If the app does not start, run it from a terminal to see which dependency is missing.

### Minimum System Requirements

| | Windows | Linux |
| :--- | :--- | :--- |
| OS | Windows 7 or higher (64-bit) | 64-bit Linux with GTK desktop (XFCE, GNOME, Cinnamon, MATE, Cosmic or similar) |
| CPU | 1 GHz | 1 GHz |
| RAM | 512 MB | 512 MB |
| Audio | Standard sound card | PulseAudio or ALSA compatible |
| Display | 1024 × 768 or higher | 1024 × 768 or higher |

---

## 📖 Documentation & Quick Reference

Full step-by-step instructions are built into the app (**Help panel**).

<img src="https://github.com/martmix/MixPerfect-Player/blob/main/assets/sreenshots/database-add-song.png" alt="Editing a song in the MixPerfect Player database" width="860">

### 🗄️ Database
- Add, edit or delete records; sort and search by artist, title, BPM, year, label or country.
- **Waveform editor** with zoom, cursor and waveform scale for precise marker placement.
- **Intro & break markers** (32-beat default), **loop markers**, **skip markers** and **beat markers**.
- **Beat Sync Test** to validate your markers before saving.

### 📁 Files
- Import folders (including subfolders) of your music directory, preview tracks and add favorites to the database.
- BPM view helps you build initial playlists from similar-tempo tracks.
- Duplicate detection — avoid adding the same track twice.

### ⚙️ Settings & Player
- Set directories, GUI theme, playlist length, song shortening rules and repetition settings.
- **Speed controls:** BPM of the first song, BPM order and maximum BPM distance (controls pitch adjustments).
- Player controls, dynamic amplitude, export to multiple audio formats and replace tracks in the playlist.

### ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `ALT + P` | Play / pause |
| `ALT + R` | Create a random playlist |
| `ALT + C` | Create a custom playlist |
| `ALT + S` | Save the current playlist |
| `ALT + L` | Load a playlist |
| `ALT + E` | Export the current playlist to an MP3 file |
| `ALT + O` | Edit the selected song (song info and mix markers) |
| `ALT + A` | Replace song with a random alternative song |

**Marker shortcuts (in the waveform editor):** `I` / `SHIFT + I` intro begin/end · `P` intro prestart · `B` / `SHIFT + B` break begin/end · `L` / `SHIFT + L` loop begin/end · `M` break mute · `C` break continue · `S` / `SHIFT + S` skip begin/end

---

## 🎬 Demo Videos

See how smoothly the player mixes songs in real time from a randomly created playlist. More videos on the [MixPerfect Player YouTube channel](https://www.youtube.com/@mixperfectradio).

---


## 📻 MixPerfect Radio

<div align="center">
<img src="https://github.com/martmix/MixPerfect-Player/blob/main/assets/sreenshots/mixperfect-radio-logo.png" alt="MixPerfect Radio" width="240">
</div>

[MixPerfect Radio](https://mixperfectradio.nl/) is a free, independent 24/7 online radio station powered by a customized version of MixPerfect Player.

It generates one continuous, beatmatched DJ mix in real time — no pre-recorded sets, playlists, advertising or talking. Every transition is calculated automatically by a dedicated mixing engine running on Linux.

The music database contains over 11,000 tracks, covering Italo Disco, Italo Dance, Euro Disco, Eurodance, Eurobeat, Italo House, Hi-NRG, Spacesynth and related genres, from the 80s and 90s classics to modern productions.

Key features of the radio system:
- Manually defined mix markers and beat information for every track.
- Real-time beatmatching and harmonic transitions.
- Intelligent track selection based on BPM and musical elements.
- Randomly scheduled special shows based on genres, periods, countries, artists and labels.
- Continuous playback without fixed schedules or repeating DJ sets.

MixPerfect Radio demonstrates how MixPerfect Player can be extended into a fully automated, professional-style radio mixing system.

[▶ Listen live](https://mixperfectradio.nl/) · [How it works](https://mixperfectradio.nl/how-it-works/) · [Browse the music database](https://mixperfectradio.nl/database/)


---

## 🔧 Technical Notes and Opportunities for Future Improvements

Some aspects of the database design reflect the project's original development as a personal tool:
- **Development:** MixPerfect Player was developed manually. AI was only used to assist with implementing some of the latest improvements, as documented in the remarks at the top of the source code.
- **AI beat detection:** Adding an AI module for automatically detecting beats and creating mix points.
- **Time values:** Marker positions are stored as strings (mm:ss.ffff), while beat positions use decimal seconds. Values are converted between formats when needed.
- **Markers and beats:** The current database uses a fixed structure for intro, break, loop and skip markers, with a fixed 32-beat grid. A more flexible relational structure could support multiple markers and variable beat patterns.
- **Genre tags and beat lists:** Multiple genres, intro beats and break beats are stored as text in single database fields. Separate relational tables would provide a cleaner and more flexible structure.

---

## ❓ FAQ

<details>
<summary><b>Which operating systems are supported?</b></summary>
<br>Windows (64-bit) and Linux (64-bit) with a GTK desktop environment.
</details>

<details>
<summary><b>Do I need to install anything?</b></summary>
<br>No. MixPerfect Player is portable — extract the ZIP to a folder of your choice and run the executable.
</details>

<details>
<summary><b>Why does my antivirus give a warning?</b></summary>
<br>Some antivirus tools may give a false positive. You can verify the file with VirusTotal.
</details>

<details>
<summary><b>Can I export mixes to other formats besides MP3?</b></summary>
<br>Yes. MixPerfect Player can export to MP3, WAV, FLAC, MP4 and more.
</details>

<details>
<summary><b>Does it support high sample rates?</b></summary>
<br>Yes. It supports all common sample rates, including 44.1 kHz, 48 kHz and 96 kHz.
</details>

<details>
<summary><b>Is there an online manual or tutorial?</b></summary>
<br>Yes. The full documentation is available at <a href="https://mixperfectplayer.nl/documentation.html">mixperfectplayer.nl/documentation.html</a> and inside the app.
</details>

---

## 🙌 Credits

**Programmed by:** Martin Verlaan, © 2024–2026, The Netherlands.

- **Language:** [PureBasic](https://www.purebasic.com/), © Fantaisie Software, France.
- **Icons:** [icons8.com](https://icons8.com).
- **Font:** Bebas-Regular, © Ryoichi Tsunekawa, Japan.
- **Audio library:** [BASS](https://www.un4seen.com/), © Un4seen Developments Ltd, UK.
- **BASS add-ons:** BASSmix, BASSOPUS, BASSFLAC, BASSenc, BASSenc_FLAC, BASSenc_MP3, BASSenc_OGG, BASSenc_OPUS (© Un4seen Developments Ltd, UK); BASS_AAC (© Sebastian Andersson, contributions by M. Bakker, Nero AG); BASS_FX (© Arthur Aminov, Israel); TAGS (© Wraith, contributions by Ian Luck, Dylan Fitterer, Chris Troesken).
- **Thanks to:** PureBasic forum members **Wilbert** (waveform assembler procedure) and **ChrisRfr** (ObjectTheme library).

---

## 📄 License

MixPerfect Player is **freeware** and may only be distributed free of charge and in its original, unmodified form. Commercial sale or bundling with paid products is not permitted. Use of this software is entirely at your own risk. The developer accepts no liability for any damage or data loss from the use of this application.

The project is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International Public License**:

[![CC BY-NC-SA 4.0](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey)](https://github.com/martmix/MixPerfect-Player/blob/main/LICENSE)

See the full license in [LICENSE](https://github.com/martmix/MixPerfect-Player/blob/main/LICENSE).

---

<div align="center">

**Bugs & ideas:** [GitHub Issues](https://github.com/martmix/MixPerfect-Player/issues)

Made with ♥ for DJs and music lovers.

</div>
