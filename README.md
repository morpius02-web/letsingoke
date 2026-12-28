# 🎤 LetSingOke

A modern karaoke player for Android. Sing along with your own song files, search karaoke videos on YouTube, get scored on your pitch, challenge a friend in Battle Mode, play music mini games, play classic arcade games, watch movies and live TV, and record your performance with video and lyrics.

**Current version:** 5.1.0 · versionCode 510

---

## 🆕 What's new in 5.1.0

- **Movie Oke fixed** — Movie Oke now plays real H.264 MP4 streams (with DASH as fallback) from the MovieBox TV BFF server instead of failing to play. Signed POST requests fixed so Movies, TV Series and Filters lists load again. If the built-in MovieBox hosts are blocked in your region, set **Settings → Server** to `https://streamoke.vercel.app` or your own MovieBox API proxy, or use a VPN.
- **Portrait mode on all devices** — The app now locks to portrait orientation on phone, tablet, TV box, and Android TV. All screens reflow at every breakpoint (390px to 1440px).
- **UI fixes** — Fixed all UI conflicts and layout bugs. Focus rings, D-pad navigation, and touch targets re-synced across menu, search and side panel. No overlapping elements, no broken cards, no clipped text.
- **Bug fixes** — Fixed `NaN min` on movie details with text durations (1h 26m, 2h 21m). Removed Year-End Mega Sale promo banner from playable series. Fixed movie list signed requests failing with "Cannot reach the movie server".

---

## 🆕 What's new in 4.4.14

- **Movie Oke server fixed** — Movie Oke no longer shows the "Server only returned an app-upgrade notice video" error. It now resolves real playable H.264 MP4 streams from the MovieBox TV BFF, with DASH as a fallback, instead of the 23-second dummy clip.
- **Movies, TV Series and Filters load again** — Fixed signed POST requests from the app (Content-Type and Content-Length now match the signature), so lists no longer fail with "Cannot reach the movie server".
- **No more `NaN min`** — Movie details with text durations such as `1h 26m` or `2h 21m` now display correctly.
- **Cleaner home** — The "Year-End Mega Sale" promo banner no longer appears as a playable series.
- **Updated Movie Oke server** — Current MovieBox API signing, real DASH manifest resolution, and a TV BFF H.264 source.

> Earlier in 4.4.9: the Ani Oke tile was removed from the Stream Oke hub, leaving YouTube Oke, IPTV Oke and Movie Oke.

---

## ✨ Features

### Karaoke
- Karaoke player with synced lyrics, countdown, and adjustable lyric font and shadow
- Smooth lyric drop on Pitch Guide, then back to place when the guide is turned on
- Built-in song library, with song search, new songs, rankings, and a song book
- Search songs by title, artist or numeric code, with Recently Added and top-50 Rankings views
- **Melody Jukebox** — music-only mode with melody voices (piano, guitar, flute, sax and more), adjustable melody volume, synced lyrics, and playlists you can create, add to and delete
- Add your own songs and files by importing them
- Singer 1 / Singer 2 modes for duets
- Tempo, key, and lyric-sync adjustments during playback
- **Melody key notes** — full chromatic key list with low and high octaves, applied through the same KEY control the player uses
- Background visuals: videos, photos, or your camera
- Scoring with **Easy / Medium / Hard** difficulty, **Random** or **Microphone** score mode, and fanfare sounds
- **Score Line** — one MP3 per score category plus a synced text editor for each tier
- **Number key sounds** — soft tick, spoken digit, or your own MP3, played from the remote and the on-screen keypad
- Optional downloads: prebuilt songs, background photos, background videos, and soundfonts
- **Lite Mode** — available on every device, including 16 GB boxes, with max performance in Karaoke Player, Stream Oke and games

### 🎬 YouTube Oke
Search karaoke videos on YouTube and queue them up.
- New UI with new service tiles
- Queue, queue all, play next, skip, reorder, or clear the queue
- **Fair turns** mode rotates singers in the queue
- Favorites and saved playlists
- Backup code to copy and restore your data
- **Automatic picture quality** — the player reads your connection speed and picks the resolution
- Fast search: two requests instead of seven, with fallbacks only if both fail
- True full view with the original logo, and no stutter after leaving full view
- Cleaner playback: ad elements are hidden and skipped inside the player
- **Loudness stage** — MSE/blob playback is boosted to match the rest of the app, without distortion; progressive cross-origin sources are left untouched to avoid silence

### 🍿 Movie Oke
Browse, search, and watch movies and TV series.
- Trending, Movies, TV Series, and Downloads tabs
- **Continue Watching**: picks up where you stopped, with a Resume button and a progress bar
- Series remember your last episode and move on to the next one
- Subtitles, playback speed, quality selection, and episode picker
- **English subtitles and outline-only text on by default**, so a fresh install is readable on a TV
- **Scale option** in the player menu: Fit, Fill, or Stretch to your screen
- **Poster previews** while the library loads, with a proper D-pad dialog system
- **Adaptive quality cap** for low-RAM devices
- **Real H.264 MP4 streams first**, DASH as fallback — plays on phones, tablets and Android TV without HEVC trouble
- **Working Movies / TV Series / Filters lists** — signed requests from the app are accepted by the MovieBox API
- Download titles for offline viewing
- Fast, smooth browsing with instant loading from the last session and prefetching of details
- **Faster first open:** Movie Oke is warmed up in the background shortly after the app starts
- Full remote and D-pad support on TV

### 📺 IPTV Oke
Watch live channels with a country filter and full-screen playback.
- **Channel cards** with logo, name and group, instead of a plain list
- Flag icons now render correctly as icons — no literal image markup on the tiles
- **Search and category filter** on the channel list
- **Philippine channels pinned to the top** (GMA, A2Z, Cinemo), with the Philippines list open by default
- Server playlist and local channel list merged, with ClearKey stream handling
- **Direct playback** — no relay server or PC needed, with an automatic fallback if a link drops
- **HLS through hls.js** for readable audio and the shared loudness stage, with a fallback to the native player for streams hls.js cannot handle

### 🌐 Stream Oke
Watch streamed video inside the app, with a hub for every source: YouTube Oke, IPTV Oke and Movie Oke. Each service has its own tile colour and top strip.
- **Consistent volume across sources** — a soft-knee loudness stage (~+5 dB, no hard clipping) lifts streams to the level of the native player
- Media volume is pinned to max while in a Stream Oke player and restored to the previous level when you leave
- The booster only attaches to readable (same-origin or MSE blob) media, so cross-origin streams never go silent

### 🎮 Oke Arcade
Four music mini games, each playable on phone, tablet, and TV.
- **Guess Song:** name the tune
- **Beat Drop Oke:** a rhythm game for 1 or 2 players, Easy to Turbo difficulty, with Auto mode and a tutorial — now with a **built-in song panel** inside the mode and a **search bar** for title or artist
- **Pulse Oke:** a touch rhythm game with Easy to Fast difficulty, random song, and a tutorial
- **Pitch Perfect:** match the pitch, practice a specific part, or sing the full song — with the **song list beside the cards**, walkable with the D-pad
- TV D-pad codes are normalised for every game, so answers and menus work with a real remote
- Beat Drop Oke and Pulse Oke can be controlled from your phone using the Web Remote
- The hub now has a **Retro arcade** section with the **Arcade Oke** tile

### 🕹 Arcade Oke
Classic arcade and console games on the same TV, with the same remote.
- **MAME 0.260 non-merged set**, plus the original 5,000+ MAME 2003+ titles
- **Working only** filter so unsupported rows no longer hide the playable games
- **Bring your own ROMs:** arcade sets (`.zip`), NES (`.nes`, `.fds`), GB / GBC / GBA, and SNES — or paste a download link
- **Three NES games included:** Concentration Room, LJ65, and AccuracyCoin
- Four emulator cores: **FBNeo, MAME 2003, MAME 2003+, and FCEUmm**
- **Clean screen** while playing, a **floating thumb stick** that appears wherever your thumb lands, and a six-button A–F pad
- **Pause menu** with Resume, Player settings, Save state, Load state, Restart game, and Exit — every item reachable with the remote's arrows and OK
- **Player settings:** volume and mute, shader, screen fit, FPS, fast-forward, VSync, save slot and auto-save, touch pad layout / side / size / opacity / vibration, phone controller, and key mapping
- **The TV remote is always Player 1**; Bluetooth gamepads are detected automatically
- **Two phones, two players** through the Web Remote arcade deck

### 🎛 Karaoke Studio
Customise the player from one screen with a live preview.
- **Home tiles** — reorder tiles, set a custom home video, loop / mute it, and crop or position it
- **Countdown** — separate 3, 2, 1 and GO plates
- **Roll & fanfare** — score roll loop and custom reaction sounds
- **Score card** — accent, zoom, pan, text colours and reaction chibi
- **Lyrics & text** — reserve badge, next-song line and singer name colours
- **Interlude** — custom picture with zoom and pan
- **Melody** — 10 voices, full key list, tempo and preview
- **Score line** — six categories with their own MP3 and text line
- **Number sounds** — mode, language, accent, volume, custom tone and a portrait keypad preview
- Every control previews exactly one subject, and the preview matches what the player draws

### 🎯 Pitch Guide
A scrolling pitch bar shows the melody notes and your voice in real time.
- Octave-forgiving mode, so you can sing in your own octave
- Handles key shift (transpose)
- Mic is tuned to pick up your voice over the backing track (echo cancellation, noise suppression, adaptive noise gate)

### ⚔ Battle Mode
Two singers, one song, one turn each. The higher score wins.
- Enter both singers' names
- "You're up!" screen before each turn
- Result screen with winner, point margin, and Perfect / Good / Miss / Max combo
- Series tracker, rematch (swaps who sings first), or a new random song
- Open it from the Guess Song hub

### 🎙 Mic and Sound
- Live mic with voice effects (echo, reverb, clarity) and anti-feedback
- Pick your input: built-in, wired, USB / 2.4 GHz, or Bluetooth
- Sound Engine with soundfont support and an equalizer
- **Sealed SoundFont** — the bundled bank is encrypted with a key derived from this app's signing certificate, so it cannot be read or reused by a re-signed copy
- Mic check and live concert mode

### 📹 Recording
Record yourself singing with the camera, the backing track, and the lyrics overlay. If the live mic channel is silent, the app falls back to the mic so your voice always makes it into the recording.

### 🔗 Share Center
Share built-in songs, your own songs, your Song Book, and your video records. Shown on TV and set-top boxes.

### 📱 Web Remote
Control the app from a phone or any browser on the same network, and use your phone as a wireless mic.
- Browse songs, reserve them, and play now
- Control mic volume, tempo, and lyric timing
- Use the phone keyboard to type searches on a TV or box
- Generate a Song Book from your selected songs
- **Gamepad tab** — your phone becomes a controller for Oke Arcade and Arcade Oke
- **Arcade deck** with a landscape cabinet mode: drag the stick to move, A–F to play, COIN / START under the buttons, and Player 1 / Player 2 on the same deck
- **Add Files** on the phone sends songs, videos, photos and fonts straight to the TV
- No router? A phone hotspot works too

### 📖 How to use
A complete guide to every feature, built into the app — 14 sections, from adding your first song to troubleshooting. Always the last tile on the home screen.

### ℹ️ About
A themed About card on the home header shows the real installed version (`4.4.5`, build `445`) read from the package manager, plus credits and a link to support.

### 📺 TV friendly
Works with remote and D-pad navigation on Android TV, TV boxes, and projectors. Devices without a touchscreen are treated as a TV automatically. TV key codes now work in every web page and every game, not just the native screens. Focus borders and D-pad movement are re-synced across the menu, search screens and side panel.

### 🔄 Updates
The app checks `manifest.json` in this repository for new versions (the `appUpdate` object: `versionCode`, `versionName`, `apkUrl`, `forceUpdate`, `changelog`). Use **Settings → Check for a newer version of LetSingOke**.

---

## 📲 Install

1. Download the latest APK [LetSingOke](https://github.com/morpius02-web/letsingoke/releases/download/v4.4.5/LetSingOke.v4.4.5.apk).
2. On your phone, allow **Install unknown apps** for your browser or file manager.
3. Open the APK and install.
4. Open the app and go to settings and download the LetSingOke assets files.

**Requires:** Android 6.0 (API 23) or higher. About 2 GB of RAM is recommended; 3 GB or more is best for Movie Oke and the soundfont engine. **Lite Mode is available on every device**, including larger 16 GB boxes, when you want max performance.

**Storage:** Arcade Oke adds around 20 MB of emulator cores and bundled games. Downloaded arcade titles and movies are stored separately, so keep some free space on the device.

## 🔐 Permissions

| Permission | Why |
|---|---|
| Microphone | Singing, pitch guide, recording |
| Camera | Camera background and video recording |
| Storage / Media (audio, video, images) | Your song files, downloads, and saved recordings |
| Internet / Wi-Fi / Nearby devices | YouTube Oke, Movie Oke, IPTV, Web Remote, updates |
| Bluetooth | Wireless mics and headsets |
| Notifications / Foreground service | Keeps the app running during playback and remote sessions |
| Install packages | Installing updates |

Permissions are requested when the feature is used, not all at first launch. App data is no longer included in device backups as of 4.4.5.

## 🛠 Tips

- **Song leaks into the mic?** Lower the speaker volume or use a headset or wireless mic.
- **Wrong octave on the pitch bar?** Keep Octave-forgiving on in the Pitch Guide options.
- **No voice in a recording?** Check that the microphone permission is allowed, then try again.
- **Lyrics jump when Pitch Guide turns on?** The transition is now animated — leave it on for a moment.
- **Movie Oke search not working?** Check your internet connection and the device date and time, then try again.
- **Video does not fill the screen?** Open the player menu and change **Scale** to Fill or Stretch.
- **Stream Oke sounds quiet?** Media volume is raised automatically while streaming and restored when you leave; check the device media volume inside the player.
- **An arcade game will not start?** Arcade sets must match the selected core — re-download it with **Get games**.
- **Arcade game runs slow?** Turn on Lite Mode, close other apps, and keep save states on internal storage rather than a slow USB stick.

## 🧱 Build

The project is a decoded APK (apktool). To rebuild:

```bash
apktool b <project-folder> -o LetSingOke-4.4.5.apk -f
# then zipalign and sign with your own keystore
```

> Use `-f` whenever only `apktool.yml` changed — without it apktool reuses the cached manifest and the version number stays at the old value.

The version lives in `apktool.yml`:

```yaml
versionInfo:
  versionCode: 510
  versionName: 5.1.0
```

> The bundled SoundFont is sealed to the signing certificate. If you re-sign with a different keystore, rebuild the bank with that certificate or the Sound Engine will refuse to open it.

## ❤️ Support the Project

LetSingOke is free. If you enjoy the app, any amount of support helps keep it free and updated. Maraming salamat!

<p align="center">
  <img src="https://github.com/morpius02-web/letsingoke/releases/download/assets/gcash_qr.png" alt="GCash donation QR code" width="280">
</p>

Open GCash on your phone, tap **Scan QR**, scan this code, and enter any amount. You can also take a screenshot of the QR and use **Upload QR** in GCash. You can open this same QR in the app with the **Support me** button.

## 💬 Contact and Updates

Follow the developer on Facebook for news, updates, and support: [JKRapada02](https://www.facebook.com/JKRapada02/)

## 🙏 Credits

- [BASS](https://www.un4seen.com/) audio library (un4seen), used for playback and MIDI. Check its license for your use case.
- [EmulatorJS](https://emulatorjs.org/) and the libretro cores **FBNeo, MAME 2003, MAME 2003+ and FCEUmm**, used by Arcade Oke. Check their licenses for your use case.
- [Java-WebSocket](https://github.com/TooTallNate/Java-WebSocket)
- [Conscrypt](https://github.com/google/conscrypt)
- [Jipe Spd](https://www.facebook.com/jpdcs2001)
- DyeyKei

## ⚠️ Notes

- YouTube Oke content is provided by YouTube. Use it in line with YouTube's Terms of Service.
- Movie Oke and IPTV Oke content comes from third-party sources. Availability can change, and you are responsible for using it in line with the laws and terms that apply to you.
- Arcade Oke runs game ROMs you download or provide. Download and play only titles you are legally allowed to use.
- The bundled SoundFont is bound to this app's signing certificate; copying the bank into another APK will not work.
- Please respect the copyright of the songs and videos you use.
