# replica/test-plan.md — LetSingOke v5.1.0 test plan

Generated from recon.md flows (F01–F07). Every flow: happy path + edge cases +
negative cases. Automate with Playwright against local dev server with seed
data; manual for emails/OAuth/payments/visuals.

## F01 — Karaoke player (S01→S03→S02)

| Case | Steps | Expected |
|------|-------|----------|
| F01-H1 | Open home → search song → pick → play | Song plays with synced lyrics, countdown, pitch guide |
| F01-E1 | Empty search input | "Nothing found" message, no crash |
| F01-E2 | Very long song title (60+ chars) | Displays truncated with ellipsis, no layout break |
| F01-E3 | Emoji and accents in title | Renders correctly, search matches |
| F01-E4 | Two tabs at once | Second tab doesn't corrupt first playback |
| F01-E5 | Double click submit | Idempotent — one song only, no double queue |
| F01-E6 | Back button mid-flow | Returns to home, playback stops |
| F01-E7 | Refresh mid-flow | Song resumes or returns to picker, no crash |
| F01-E8 | Slow network | Skeleton shown, not spinner; playback starts when ready |
| F01-E9 | Offline | Error message, cached songs still browseable |
| F01-E10 | Expired session | Login prompt, no data loss |
| F01-E11 | Second user's data | Invisible — RLS scopes by user_id |
| F01-E12 | Time zones / DST | Song added at correct local time |
| F01-E13 | Mobile width (390px) | All controls reachable, lyrics readable |
| F01-E14 | Keyboard only | Can search, pick, play, pause without mouse |
| F01-E15 | Screen reader | Labels on all inputs, role=button on play/pause |
| F01-N1 | Wrong song ID | Error message, returns to search |
| F01-N2 | Deleted song | "No longer available" message |

## F02 — Movie Oke (S01→S06→S07) — PRIMARY FIX

| Case | Steps | Expected |
|------|-------|----------|
| F02-H1 | Open home → Movie Oke → browse → pick movie → play | Real H.264 MP4 stream plays (not dummy clip), subtitles load |
| F02-E1 | Empty movie list | Empty state message, not error |
| F02-E2 | Long title (1h 26m text duration) | Displays "1h 26m", not "NaN min" |
| F02-E3 | Signed POST request (Movies/TV Series/Filters) | Lists load, no "Cannot reach the movie server" |
| F02-E4 | Slow network | Skeleton posters, not blank grid |
| F02-E5 | DASH fallback when MP4 unavailable | DASH manifest resolves, dash.js plays |
| F02-E6 | YouTube embed fallback when DASH fails | Embed player loads, plays |
| F02-E7 | Subtitles on/off | Toggle works, captions sync |
| F02-E8 | Playback speed | 0.5× to 2× options work |
| F02-E9 | Quality selection | Auto / 360P / 480P / 720P / 1080P works |
| F02-E10 | Episode picker (series) | Last episode remembered, next auto-advances |
| F02-E11 | Scale (Fit/Fill/Stretch) | Video scales correctly, no black bars overflow |
| F02-E12 | Portrait mode on all devices | UI reflows, no landscape-only layout, 390px–1440px |
| F02-E13 | Mobile width (390px) | Player controls reachable, poster readable |
| F02-E14 | Keyboard only | Browse, pick, play, pause without mouse |
| F02-E15 | Screen reader | Video has captions track, controls labeled |
| F02-N1 | Movie deleted | "No longer available" message |
| F02-N2 | Server error | Error message, retry button |

## F03 — IPTV Oke (S01→S08)

| Case | Steps | Expected |
|------|-------|----------|
| F03-H1 | Open IPTV → pick channel → play | HLS stream plays via hls.js, native fallback |
| F03-E1 | Country filter (Philippines) | PH channels pinned top (GMA, A2Z, Cinemo) |
| F03-E2 | Category filter | Channels filter by group |
| F03-E3 | Search channel | Results match query |
| F03-E4 | Dead channel logo | Fallback initials circle, not blank |
| F03-E5 | Stream link drops | Automatic fallback to alternate link |
| F03-E6 | Portrait mode | Tile grid reflows, 3 per row on phone |
| F03-N1 | Channel offline | "Offline" badge, not black screen |

## F04 — YouTube Oke (S01→S05)

| Case | Steps | Expected |
|------|-------|----------|
| F04-H1 | Search karaoke → pick → play | YouTube video plays (direct stream or embed) |
| F04-E1 | Reserve song | Appears in queue with name |
| F04-E2 | Queue reorder (↑ ↓) | Priority changes, top plays next |
| F04-E3 | Play protection | Tap once = arm, tap again = play |
| F04-E4 | Room/remote | QR code generates, phone connects |
| F04-N1 | YouTube unavailable | Embed fallback loads |

## F05–F07 — Arcade, Recording, Update check

| Case | Steps | Expected |
|------|-------|----------|
| F05-H1 | Open Oke Arcade → pick game → play | Game loads, D-pad controls work |
| F06-H1 | Record performance → save | Video saved with lyrics overlay |
| F07-H1 | Settings → check update | Reads manifest.json v5.1.0, offers APK download |

## Negative (all flows)

| Case | Steps | Expected |
|------|-------|----------|
| N-gen-1 | Wrong credentials | Error, no account access |
| N-gen-2 | Permission denied | "No access" message, not crash |
| N-gen-3 | Deleted record | "No longer available", not 500 |

## Automation

- Playwright, one spec per flow, `e2e/` directory
- Selectors by role/label (`getByRole('button', { name: 'Play' })`), never CSS classes
- Fail on console errors, fail on any 5xx response
- axe accessibility scan on each screen (@axe-core/playwright)
- `npm i -D @playwright/test && npx playwright install chromium`
- `npx playwright test`

## Manual (cannot automate)

- Emails arriving (auth magic links)
- OAuth with real providers
- Payments end to end (Stripe test card 4000 0000 0000 0002)
- Visual glitches on real devices (phone, tablet, TV box, Android TV)
- Portrait mode on all device classes

## Bug reporting

Format: `replica/bugs/bug-report.md` template — ID, severity, steps, expected,
actual, evidence. Severity: S1=data loss/security/payments/core blocked,
S2=feature broken no workaround, S3=workaround/visibly wrong, S4=cosmetic.

Ship nothing with an open S1.
