# replica/build-log.md — LetSingOke v5.1.0 build log

One line per screen/work item: ID, date, status (done/partial/blocked), what is
missing, what was harder than expected.

| ID | Date | Status | Summary |
|----|------|--------|---------|
| manifest v5.1.0 | 2026-12-28 | done | Version bumped 4.4.14→5.1.0 (code 454→510), changelog written, pushed to GitHub |
| streamoke recon | 2026-12-28 | done | Observed streamoke.vercel.app as user: /nat proxy, /yt/video, /yt/dash, H.264 MP4 first + DASH fallback, dash.js, same-origin /proxy, YouTube embed fallback, backdrop-filter:none on low-end, content-visibility, lazy images, D-pad navigation, TV overscan, portrait+landscape MQs |
| recon.md | 2026-12-28 | done | Screen inventory (S01–S20), flows (F01–F07), known issues, component list |
| features.csv | 2026-12-28 | done | 20 rows, must/should/could priority, clone column yes/partial/no |
| tokens.json | 2026-12-28 | done | Colors, type, spacing, radius, shadow, motion, layout, 11 contrast pairs |
| contrast check | 2026-12-28 | done | 11 pairs, 0 failing AA (exit 0) |
| tokens.css | 2026-12-28 | done | Custom properties + usage notes |
| tailwind.config.js | 2026-12-28 | done | Theme mapping from tokens |
| components.md | 2026-12-28 | done | 12 component specs with variants, states, tokens, a11y |
| BLOCKED: APK source | 2026-12-28 | blocked | GitHub repo has only manifest.json + README.md. No smali, res/, layouts, AndroidManifest.xml. Cannot fix Movie Oke playback, add portrait mode, or rebuild APK without decoded apktool project. |

**Next:** Obtain the decoded apktool project folder from the user, then:
1. /replica-build — fix Movie Oke playback (MovieBox TV BFF + signed POST), add
   portrait orientation (AndroidManifest.xml screenOrientation="portrait"),
   reflow all layouts for 390px–1440px, fix UI conflicts
2. /replica-test — test plan, e2e specs, bug reports
3. /replica-diff — feature parity + layout diff vs screenshots
4. Publish APK release v5.1.0 to GitHub Releases
