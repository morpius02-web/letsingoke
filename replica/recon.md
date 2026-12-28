# Recon: LetSingOke (v4.4.14 → v5.1.0 fix)

> Status: RECON — based on README.md (v4.4.14) and streamoke.vercel.app observed as a user.
> The GitHub repo contains only manifest.json + README.md. The actual APK source
> (smali, res/, layouts, AndroidManifest.xml) is NOT in this repo and is required
> to fix playback, add portrait mode, and rebuild. Ask the user for the decoded
> apktool project folder.

## App identity

- **Name:** LetSingOke
- **Current version:** 4.4.14 (versionCode 454) — bumped to 5.1.0 (versionCode 510) in manifest.json
- **Platform:** Android (APK, decoded with apktool). Android 6.0+ (API 23).
- **Repo:** https://github.com/morpius02-web/letsingoke
- **Update channel:** manifest.json `appUpdate` object (versionCode, versionName, apkUrl, forceUpdate, changelog)
- **Signed:** Same certificate as v4.4.13/v4.4.14 — in-place update without uninstall.

## Screens (S-IDs) from README feature list

| ID | Screen | Purpose | States |
|----|--------|---------|--------|
| S01 | Home | Home tiles (karaoke, Stream Oke hub, arcade, studio, etc.) | empty, loading, filled, error |
| S02 | Karaoke Player | Synced lyrics, countdown, pitch guide, scoring, tempo/key/lyric-sync | default, playing, paused, loading, error |
| S03 | Song Library / Search | Search by title/artist/code, Recently Added, Rankings, Song Book | empty, loading, filled, error |
| S04 | Melody Jukebox | Music-only mode, melody voices, volume, playlists | default, playing, paused |
| S05 | YouTube Oke | Search karaoke videos, queue, reserve, play next | empty, loading, filled, error |
| S06 | Movie Oke | Browse/search/watch movies & TV series | empty, loading, filled, error, no-permission |
| S07 | Movie Details / Player | Subtitles, playback speed, quality, episode picker, scale | playing, paused, loading, error, download |
| S08 | IPTV Oke | Live channels, country filter, category, search | empty, loading, filled, error |
| S09 | Stream Oke Hub | Hub tiles: YouTube Oke, Movie Oke, IPTV Oke | empty, loading, filled |
| S10 | Oke Arcade | Guess Song, Beat Drop Oke, Pulse Oke, Pitch Perfect | default, playing, tutorial, error |
| S11 | Arcade Oke | MAME/FBNeo/FCEUmm emulators, ROMs, save states | default, playing, paused, error |
| S12 | Karaoke Studio | Customise player with live preview | default, preview |
| S13 | Pitch Guide | Scrolling pitch bar, mic tuning | default, listening |
| S14 | Battle Mode | Two singers, result screen, rematch | default, result |
| S15 | Mic & Sound | Input selection, voice effects, equalizer, soundfont | default |
| S16 | Recording | Record with camera + backing track + lyrics | recording, paused, saved, error |
| S17 | Share Center | Share songs, song book, video records | default |
| S18 | Web Remote | Control from phone browser | default, connected |
| S19 | Settings / About | Version, check for updates, support | default |
| S20 | Downloads | Offline movies, songs, assets | empty, loading, filled, error |

## Flows (F-IDs) from recon

| ID | Flow | Screens | Core loop |
|----|------|---------|-----------|
| F01 | Sing a song | S01 → S03 → S02 | Search → pick → play with lyrics |
| F02 | Watch a movie | S01 → S06 → S07 | Browse → pick → play with subtitles |
| F03 | Watch live TV | S01 → S08 | Pick channel → play HLS |
| F04 | Queue karaoke | S01 → S05 | Search → reserve → queue → play |
| F05 | Play arcade game | S01 → S10/S11 | Pick game → play |
| F06 | Record performance | S01 → S16 | Record → save → share |
| F07 | Check for update | S19 | Read manifest.json → download APK |

## Known issues (user-reported + observed)

### Movie Oke (S06/S07) — PLAYBACK BROKEN (primary fix)
- **Symptom:** Movie Oke is slow and does not play ("hindi na rin nag plaplay").
- **Root cause (from v4.4.14 changelog):** Previously returned a 23-second dummy clip or an "app-upgrade notice video" instead of real streams.
- **Fix in v4.4.14:** Resolves real H.264 MP4 streams from MovieBox TV BFF, DASH fallback, signed POST requests fixed.
- **v5.1.0 requirement:** Confirm the MovieBox server endpoint + signing matches streamoke.vercel.app. See streamoke findings below.

### streamoke.vercel.app — server & playback optimization (observed as user)

The web app at https://streamoke.vercel.app is the reference for Movie Oke / Stream Oke playback. Observed as a normal user (no source copying — clean room):

**Server / API:**
- Same-origin proxy: `/nat` replays signed Android.http requests server-side (returns body + `x-user` token header)
- Movie Oke: `/yt/video?id=` returns playable URL; `/yt/dash?id=` returns DASH manifest
- YouTube Oke: `/yt/search?q=` for search; `/yt/video?id=` for direct stream; `/yt/dash?id=` for DASH
- IPTV: direct HLS links, ClearKey handling, no relay server
- Room/remote: `/ytlink/create`, `/ytlink/{room}/state`, `/ytlink/{room}/enqueue`

**Playback optimization:**
- H.264 MP4 streams first, DASH as fallback (plays on phone/tablet/TV without HEVC trouble)
- `dash.js` for DASH playback (`/dash.all.min.js` loaded locally)
- YouTube `youtube-nocookie.com/embed/` iframe as fallback when DASH fails
- Video URL goes through same-origin `/proxy` (googlevideo blocks cross-origin CORS)
- Play chain: muxed stream → DASH direct → embed fallback
- `object-fit: contain` with scale options (Fit / Fill / Stretch)
- Subtitles, playback speed, quality selection, episode picker

**Performance (measured on MT6735P tablet: 99% janky frames, 21ms median):**
- `backdrop-filter: none` on low-end devices (blur = full-screen offscreen pass per frame)
- `content-visibility: layout style paint` for offscreen sections
- Lazy loading images (`loading="lazy"`, `decoding="async"`)
- Skeleton shimmer placeholders (`pc.sk`)
- `contain: layout style` on grids
- `scroll-behavior: smooth` / `auto` per device class
- Preconnect/dns-prefetch to upstream hosts

**Design system (purple/blue/cinema):**
- `--bg:#05030c`, `--panel:#0b0716`, `--accent:#8b5cf6`, `--blue:#3b82f6`
- Unified dialog system (LsoDialog): violet card, lilac hairline, gradient pill actions
- D-pad spatial navigation (arrow keys / TV remote reach every focusable item)
- TV key normalization (19..22 → arrows, 66/23/160 → Enter)
- Focus rings visible from couch (2px ring, cyan-blue + deep-violet halo)
- TV-safe overscan padding (1.4vw each side at ≥1100px)
- Portrait + landscape media queries; portrait-first type scale tied to vh/vw

### Portrait mode (user request)
- **Requirement:** Portrait orientation on ALL devices (phone, tablet, TV box, Android TV)
- **Current:** Unknown — need APK source to check `AndroidManifest.xml` `screenOrientation` and layout resources
- **Fix:** Set `android:screenOrientation="portrait"` (or `sensorPortrait`) in manifest; ensure all layouts reflow at 390px–1440px widths

### UI conflicts & bugs (to verify in APK source)
- NaN min on movie details with text durations (1h 26m, 2h 21m) — reportedly fixed in v4.4.14, verify
- Year-End Mega Sale promo banner appearing as playable series — reportedly removed, verify
- Movie list signed requests failing — reportedly fixed, verify
- Focus borders / D-pad movement re-synced across menu, search, side panel — verify no conflicts

## Components (from streamoke.vercel.app + README)

| Component | Variants | States | Tokens | Used on |
|-----------|----------|--------|--------|---------|
| Button | primary, secondary, ghost, danger | default, hover, active, focus-visible, disabled, loading | bg accent, text on-accent, radius md, font sm/600 | S01,S02,S05,S06,S07,S09 |
| Card (poster/tile) | movie, channel, song | default, focus, loading, skeleton | bg panel, border line, radius md | S03,S05,S06,S08,S09 |
| Player | video, audio | playing, paused, buffering, error, fullscreen | bg #000, radius none | S02,S07,S08,S05 |
| Modal / Dialog | alert, confirm, notice | open, closed, focus-trapped | bg dlg-bg, border dlg-line | All |
| Search input | text | default, focus, error, loading | bg panel, border line | S03,S05,S06,S08 |
| Tabs | horizontal scroll | default, active | bg raised, text ink | S06,S09 |
| Episode picker | grid | default, selected, watched | bg card2, border accent | S07 |
| Quality selector | dropdown | default, open, selected | bg panel, border line | S07 |
| Scale toggle | Fit/Fill/Stretch | default, active | bg raised | S07 |

## What's missing (needs APK source to verify)

- `AndroidManifest.xml` — `screenOrientation`, `usesCleartextTraffic`, `networkSecurityConfig`
- `res/layout/*.xml` — all layout files for portrait/reflow
- `res/values/colors.xml`, `dimens.xml`, `styles.xml` — token values
- `smali/` — playback logic, MovieBox API calls, signed requests
- `assets/` — bundled soundfont, songs, backgrounds

## Next steps (blocked until APK source is available)

1. Obtain the decoded apktool project folder from the user
2. Run `/replica-design` — tokens.json, tokens.css, contrast check (AA zero failures)
3. Run `/replica-build` — fix Movie Oke playback, add portrait mode, fix UI conflicts
4. Run `/replica-test` — test plan, e2e specs, bug reports
5. Run `/replica-diff` — feature parity + layout diff
6. Publish APK release v5.1.0 to GitHub Releases