# replica/design/components.md — LetSingOke v5.1.0 component specs

Generated from recon.md. Every component block lists variants, sizes, states,
tokens, a11y requirements, and which screens use it. Built once in isolation
(/design route or Storybook) before any screen.

---

## Button

```
variants  primary, secondary, ghost, danger
sizes     sm 32px, md 40px, lg 48px
states    default, hover, active, focus-visible (2px ring, accent), disabled, loading
tokens    bg accent, text on-accent, radius md, font sm/600
a11y      real <button>, visible focus ring, loading keeps label for screen readers,
          disabled has aria-disabled, no focus escape
used on   S01, S02, S05, S06, S07, S09
```

**Notes:** Primary uses gradient purple→blue (streamoke cinema skin). Ghost has no
bg, only border-input. Danger uses red gradient. Loading state shows spinner
inside button, label preserved for SR.

---

## Card (poster / tile)

```
variants  movie, channel, song, episode
sizes     md (default), lg (hero)
states    default, focus (2px ring, accent), loading (skeleton shimmer), empty
tokens    bg surface, border border-input, radius md, shadow md
a11y      focus ring visible from couch (TV), D-pad reachable, alt text on poster
          images, role=button on interactive cards
used on   S03, S05, S06, S08, S09
```

**Notes:** Movie posters use aspect-ratio 2/3. Channel tiles use 16:9. Skeleton
shimmer (not spinner) during load. Focus ring: cyan-blue inner + deep-violet
outer halo.

---

## Player (video / audio)

```
variants  video, audio
sizes     fs (fullscreen), inline
states    playing, paused, buffering (spinner + cues), error (message), fullscreen
tokens    bg #000, radius none, controls text-dark on surface
a11y      <video> with controls, captions track, captions label, play/pause
          keyboard reachable, volume slider, quality selector, scale (Fit/Fill/Stretch)
used on   S02, S05, S06, S07, S08
```

**Notes:** H.264 MP4 first, DASH fallback, YouTube embed as last resort. Same-origin
/proxy for CORS-blocked streams. Cue text: white with text-shadow. Scale option
in player menu.

---

## Modal / Dialog

```
variants  alert, confirm, notice
sizes     md (default), lg
states    open, closed, focus-trapped
tokens    bg dlg-bg (violet gradient), border dlg-line (lilac), radius xl
a11y      role=dialog, aria-modal=true, focus trapped inside, Escape closes,
          D-pad cycles buttons, primary button focused on open
used on   All screens (S01–S20)
```

**Notes:** Unified dialog system (LsoDialog). Matches streamoke "Support me" popup.
Backdrop: #05020cd9. Primary button: purple→blue gradient. Danger button: purple→blue
gradient (distinguished by label).

---

## Search input

```
variants  text
sizes     sm (header), md (page)
states    default, focus (2px ring, accent), error (border danger), loading
tokens    bg panel, border border-input, text text, radius full
a11y      <input type="search"> with label, autocomplete="off", clear button,
          keyboard reachable, enterkeyhint="search"
used on   S03, S05, S06, S08, S09
```

**Notes:** Header search is compact (height 3.1rem). Page search is full-width.
Focus ring: 3px cyan-blue with deep-violet halo.

---

## Tabs

```
variants  horizontal-scroll
sizes     md
states    default, active (gradient bg, white text)
tokens    bg raised, border line, text text, text-active on-accent
a11y      role=tablist, role=tab, aria-selected, arrow-key navigation,
          visible focus indicator
used on   S06, S09
```

**Notes:** Tabs scroll horizontally on narrow screens. Active tab uses purple→blue
gradient. Inactive tabs are muted.

---

## Episode picker

```
variants  grid
sizes     sm (mobile), md (TV)
states    default, selected (gradient border, blue bg), watched (green bg)
tokens    bg card2, border accent, radius md
a11y      D-pad navigable, episode number + title, watched indicator (SR label)
used on   S07
```

**Notes:** Series remember last episode. Next-episode auto-advance. Scale option
applies to video, not episode grid.

---

## Quality selector

```
variants  dropdown
sizes     md
states    default, open, selected
tokens    bg panel, border border-input, radius md
a11y      role=combobox, aria-expanded, keyboard open/close, SR announces selection
used on   S07
```

**Notes:** Options: Auto, 360P, 480P, 720P, 1080P. Default Auto. Low-RAM adaptive cap.

---

## Scale toggle

```
variants  Fit / Fill / Stretch
sizes     md
states    default, active
tokens    bg raised, border line, text text, text-active on-accent
a11y      role=radio group, each option role=radio, aria-checked
used on   S07
```

**Notes:** Player menu item. Persists per user. Default: Fit.

---

## Focus ring (global)

```
tokens    ring-2 ring-accent ring-offset-2 ring-offset-bg
a11y      visible on every interactive element, D-pad and keyboard,
          2px ring + deep-violet outer halo (TV-safe from couch)
used on   All interactive components
```

**Notes:** Never outline:none without replacement focus style. :focus-visible
paints ring; :focus paints ring for D-pad programmatic focus.

---

## Layout shell

```
variants  home, player, modal
breakpoints sm 390px, md 760px, lg 1100px
tokens    bg bg, max-width max-content-width, overscan tv-overscan
a11y      skip-to-content, landmark roles, heading hierarchy h1→h6
used on   All screens
```

**Notes:** Portrait orientation locked on all devices. TV overscan padding
1.4vw each side at ≥1100px. Header height 2.8rem.

---

## Next: build primitives

Build each component once in isolation (Storybook or /design route), screenshot
the page, verify contrast (AA zero failures), then proceed to /replica-build.