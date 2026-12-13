---
name: HAL 9000 Media Command Center
description: A home media command center watched over by HAL 9000, in dark red glass over an ember glow.
colors:
  ember-ground: "#0a0405"
  hal-red: "#FF2A1F"
  ember-orange: "#FF7A45"
  action-flame: "#FF6A3A"
  action-crimson: "#E11D48"
  glass-fill: "rgba(255,236,228,.075)"
  glass-fill-raised: "rgba(255,236,228,.13)"
  glass-line: "rgba(255,255,255,.09)"
  bone-white: "#F4F4F5"
  text: "#D4D4D8"
  ash: "#C9B9B4"
  smoke: "#9A8A86"
  label-blush: "rgba(255,220,205,.62)"
  status-ok: "#34D399"
  status-warning: "#FBBF24"
  status-info: "#60A5FA"
typography:
  headline:
    fontFamily: "Plus Jakarta Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Inter, Roboto, sans-serif"
    fontSize: "26px"
    fontWeight: 700
  title:
    fontFamily: "Plus Jakarta Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Inter, Roboto, sans-serif"
    fontSize: "14px"
    fontWeight: 600
  body:
    fontFamily: "Plus Jakarta Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Inter, Roboto, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.4
  hal-voice:
    fontFamily: "Plus Jakarta Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Inter, Roboto, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.35
  label:
    fontFamily: "JetBrains Mono, ui-monospace, SF Mono, Cascadia Mono, Consolas, monospace"
    fontSize: "11px"
    fontWeight: 700
    letterSpacing: "0.16em"
  data:
    fontFamily: "JetBrains Mono, ui-monospace, SF Mono, Cascadia Mono, Consolas, monospace"
    fontSize: "17px"
    fontWeight: 600
  meta:
    fontFamily: "JetBrains Mono, ui-monospace, SF Mono, Cascadia Mono, Consolas, monospace"
    fontSize: "12px"
    fontWeight: 400
  tv-figure:
    fontFamily: "Plus Jakarta Sans, system-ui, sans-serif"
    fontSize: "30px"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "-0.03em"
rounded:
  chip: "6px"
  button: "10px"
  control: "12px"
  quick: "18px"
  glass: "20px"
  dock: "28px"
  pill: "999px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "10px"
  lg: "14px"
  xl: "16px"
components:
  glass-card:
    backgroundColor: "{colors.glass-fill}"
    rounded: "{rounded.glass}"
    padding: "13px 14px"
  button-primary:
    backgroundColor: "{colors.action-crimson}"
    textColor: "{colors.bone-white}"
    rounded: "{rounded.button}"
    padding: "8px 12px"
  button-primary-big:
    backgroundColor: "{colors.action-crimson}"
    textColor: "{colors.bone-white}"
    rounded: "{rounded.button}"
    padding: "15px"
  button-secondary:
    backgroundColor: "{colors.glass-fill-raised}"
    textColor: "{colors.bone-white}"
    rounded: "{rounded.button}"
    padding: "8px 12px"
  status-pill:
    textColor: "{colors.status-ok}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "3px 8px"
  source-usenet:
    textColor: "{colors.status-info}"
    typography: "{typography.label}"
    rounded: "{rounded.chip}"
    padding: "3px 7px"
  source-pc:
    textColor: "{colors.ash}"
    typography: "{typography.label}"
    rounded: "{rounded.chip}"
    padding: "3px 7px"
  search-input:
    backgroundColor: "{colors.glass-fill}"
    textColor: "{colors.bone-white}"
    rounded: "{rounded.control}"
    padding: "12px 14px"
  tab-bar:
    rounded: "{rounded.dock}"
    padding: "8px 6px"
---

# Design System: HAL 9000 Media Command Center

<!-- Recorded from the shipped HAL screens: app_page.py (the phone app at /app, "Ember" layer), hal_server.py (HAL's phone pages) and hal_tv_page.py (HAL's TV screen). mobile_page.py (the older teal NZB Command Center page) is legacy: see Do's and Don'ts. -->

## Overview

**Creative North Star: "The Ember Glass"**

Every screen is a dark room lit by one source: HAL's eye. The ground is near-black with a red cast, warmed from behind by a slow ember glow that gathers above the middle of the screen, where HAL sits. Information floats over it on panes of smoked, faintly red glass, and every light on the page (the active tab, the primary button, the gauges, the sweep around the eye) borrows its warmth from that same glow.

HAL is the hearth, not a mascot. His eye (a brushed-metal rim, a black ring, a glass lens with a light that looks around) is the largest and brightest thing on Home and on the TV, and everything else is quieter than he is. Readouts are set in a mono face, like an instrument panel; HAL's own words are set in italics, like a voice. The look should feel calm and watchful: when all is well, very little moves.

The only motion in the background is the eye itself and one slow radar sweep around it. Busy ambient motion (drifting embers, sparks, waveforms) has been tried and removed, and stays out.

**Key Characteristics:**
- One warm light source: HAL's red eye over an ember-glow ground.
- Smoked glass panels with a hairline top highlight, not opaque cards.
- Mono uppercase labels with wide tracking; italic sentences for HAL's voice.
- Colour carries meaning: red is HAL and action, green/amber/red is status, blue means Usenet.
- Calm by default: only the eye and the sweep move.

## Colors

A single warm family (black-red ground, ember orange, flame-to-crimson action) with three cool or neutral status colours that are only used for meaning.

### Primary
- **HAL Red** (#FF2A1F): HAL's eye, critical states, progress fill in the player, the "critical" ring around the eye. The identity colour; never decorative.
- **Ember Orange** (#FF7A45): the active tab, text buttons and links ("See all"), progress bars, the typing caret.
- **Action Flame → Crimson** (#FF6A3A → #E11D48, at 135deg): the primary action button and the TV-off quick button. The only gradient fill on a control.

### Neutral
- **Ember Ground** (#0a0405): the page, under the ember glow (`#ember`: radial red-brown light at 50% 24%, falling to #070203 at the edges).
- **Glass Fill** (rgba(255,236,228,.075)) and **Raised Glass** (rgba(255,236,228,.13)): controls and secondary buttons. Cards use a brighter white gradient (see Elevation).
- **Glass Line** (rgba(255,255,255,.09)): row dividers inside lists; panel borders are rgba(255,255,255,.12).
- **Bone White** (#F4F4F5): titles and primary text. **Text** (#D4D4D8): HAL's sentences and body copy. **Ash** (#C9B9B4): secondary values and metadata. **Smoke** (#9A8A86): section labels, inactive tabs, empty states.
- **Label Blush** (rgba(255,220,205,.62)): the small mono card labels, tinted toward the ember.

### Status
- **OK Green** (#34D399), **Warning Amber** (#FBBF24), **Critical** (HAL Red #FF2A1F): status dots (with a matching glow), pills, bars, and the ring around HAL's eye. Pills sit on a dark tint of their colour (#0f2a20 green, #2e2408 amber).
- **Usenet Blue** (#60A5FA): reserved for "this plays from Usenet" (the source chip on rgba(96,165,250,.14)) and info pills. Grey Ash on rgba(255,255,255,.07) means "on your PC".
- The TV screen uses brighter variants for distance viewing: #7cf5b5 ok, #ffc46b warning, #ff7a6b critical, #9cc8ff info.

### Named Rules
**The One Light Rule.** Every warm light on a screen comes from HAL's glow: glows, active states and highlights are red-orange, never another hue.

**The Meaning-Only Colour Rule.** Green, amber and blue appear only when they mean something (healthy, needs attention, Usenet). If a colour carries no status, it is a shade of the ember family or a neutral.

## Typography

**Body and Display Font:** Plus Jakarta Sans (fallback -apple-system, Segoe UI, Inter, Roboto, sans-serif), loaded from Google Fonts at 400–800. Friendly and round enough for a household app, firm at 700–800 for figures.
**Label and Data Font:** JetBrains Mono (fallback ui-monospace, SF Mono, Cascadia Mono, Consolas). The instrument-panel voice: every label, readout, size, speed and timestamp.

### Hierarchy
- **Headline** (700, 26px): page titles on the phone.
- **Title** (600, 14px): card titles, list-row names, release names.
- **Body** (400, 15px, line-height 1.4): default text.
- **HAL's Voice** (400 italic, 16px on Home, 15px elsewhere, 20px on desktop width, line-height 1.35): HAL's sentences, typed out with an Ember Orange caret. On the TV: 300 italic, 17px.
- **Label** (mono 700, 10.5–11px, uppercase, tracking 0.14–0.16em): section headers ("DOWNLOADS"), card labels, and the brand line at the top (0.32em).
- **Data** (mono 600, 17–18px, units in 11px Ash): numbers in stat strips and tiles.
- **Meta** (mono 400, 12px, Ash): secondary lines under row titles, sizes, dates.
- **TV Figure** (800, 30px, tracking -0.03em, line-height 1): big numbers on HAL's TV detail pages.

**The Instrument Rule.** If it is a measurement, a label or a code, it is mono. If it is HAL speaking, it is italic sans. Never set HAL's words in mono.

## Layout

- **Phone (checked at 390x844):** one column, max-width 640px, 16px side padding, safe-area insets on top and bottom, 100px bottom padding to clear the floating tab bar. Cards stack with a 10px gap.
- **Desktop (min-width 1000px):** a 232px sticky sidebar replaces the tab bar; content becomes a three-column grid (1.25fr 1fr 1fr, 16px gap), with 26px/30px padding.
- **Sheets:** slide up from the bottom on phone (max 92vh, top radius 20px); centred with full 20px radius on desktop.
- **TV (1920x1080):** drawn on a fixed 960x540 stage scaled up. HAL's eye and words sit in the middle; glass panels sit on either side; detail pages use a two-row grid of glass cards with 10px gaps and a key hint along the bottom.
- **Rhythm:** a 4/8/10/14/16px rhythm; inner card padding 13px by 14px; list rows 11px by 14px.

## Elevation & Depth

Depth comes from glass, not stacking: panels are translucent, blurred, and lifted by one soft shadow and a hairline highlight along the top edge.

**Shadow Vocabulary:**
- **Glass card** (`0 12px 30px rgba(0,0,0,.32), inset 0 1px 0 rgba(255,255,255,.14)` with `backdrop-filter: blur(18px) saturate(150%)`): cards and lists. Fill: `linear-gradient(160deg, rgba(255,255,255,.11), rgba(255,255,255,.035) 60%)`, border 1px rgba(255,255,255,.12).
- **Glass control** (`inset 0 1px 0 rgba(255,255,255,.12)` with `blur(16px)`): quick buttons, segmented controls, chips, the search field.
- **Floating dock** (`0 14px 34px rgba(0,0,0,.45), inset 0 1px 0 rgba(255,255,255,.14)` with `blur(22px) saturate(150%)` on rgba(40,12,10,.5)): the bottom tab bar.
- **Primary glow** (`0 8px 24px rgba(225,29,72,.35)`): the big primary button only.
- **HAL's glow** (`0 0 70px 14px rgba(255,42,18,.32)`; critical `0 0 80px 18px rgba(255,30,20,.45)`): the eye.
- **TV glass** (`0 0 26px rgba(255,40,20,.18), inset 0 1px 0 rgba(255,255,255,.1)`, fill `linear-gradient(170deg, rgba(60,16,14,.8), rgba(18,6,7,.9))`, border rgba(255,90,60,.38)): panels on HAL's TV screen, redder and more opaque for distance.

**The Hearth Rule.** Only HAL's eye and the active primary action may glow red. Everything else lifts with a neutral black shadow.

## Shapes

Soft, generous corners that get rounder as the element gets larger or more important: 6px source chips, 10px buttons, 12px controls and icon buttons, 18px quick buttons, 20px glass cards and sheets, 28px for the floating dock, full pills for status. HAL's eye and status dots are perfect circles. Progress bars are thin (4–5px) with rounded ends. No sharp corners anywhere, except the chess board's squares.

## Components

### Buttons
Quiet glass by default, one warm flame for the main action.
- **Primary** (`.btn.r`): flame-to-crimson gradient, white 600 text, 10px radius, 8px by 12px; the big variant is 16px text, 15px padding, with the primary glow. Disabled: Raised Glass fill, Smoke text.
- **Secondary** (`.btn`): Raised Glass fill, Bone White 600 text at 12.5px.
- **Confirm** (`.btn.g`): dark green tint #0f2a20 with OK Green text.
- **Text button** (in section headers): no fill, Ember Orange mono 700 11px, tracking 0.06em.
- Tap areas are enlarged invisibly for small text buttons.

### Status Pills and Source Chips
- **Status pill**: mono 600 10.5px, full radius, 3px by 8px, coloured text on a dark tint of the same colour (green, amber `.w`, neutral `.o`, blue `.s`).
- **Source chip**: USENET in Usenet Blue on blue tint, ON YOUR PC in Ash on white tint; mono 700 11px, 0.12em tracking, 6px radius. Always shown wherever something plays.

### Cards and Lists
Glass cards (20px radius) holding a mono label row and content. Lists are one glass card with rows divided by Glass Line hairlines; each row has a title (600 14px, one line, ellipsis) over a mono meta line (two-line clamp) and a right-aligned mono value.

### Alerts
A full-width banner with a status dot: warning is an amber-brown gradient (#2a1d05 → #17140b, border #4a3609), critical a red-brown one (#300908 → #170b0b, border #5a1410). Bold title, 12.5px body, optional mono snooze button.

### Inputs
Search field: glass control, 12px radius, 12px by 14px, **16px text** (smaller makes an iPhone zoom in and stay zoomed). Form fields: Raised Glass, 10px radius, mono 16px.

### Navigation
- **Phone:** a floating glass dock 12px from the sides and 10px above the safe area, 28px radius. Inactive items Smoke; the active item turns #ffb59a with an orange text-shadow and icon drop-shadow glow.
- **Desktop:** a sticky 232px sidebar on #0a0a0c; active item on #1a0b0a in Ember Orange.
- **Segmented control:** glass track, 4px inset; the active segment is a lighter fill with Bone White text.
- Icons: one family of line icons, 23px in the tab bar, 20px in the sidebar.

### HAL's Eye (signature component)
A brushed-metal rim (`linear-gradient(180deg, #9aa0a8, #2b2e33 50%, #6c7178)`), a black ring, and a lens whose light (`#fffbe0 → #ffd27a → #ff5a1f → #d4140a → #5a0402 → #000`) moves with his gaze (`--gx`, `--gy`) and breathes slowly (6s). Sizes: 140px on Home inside a 236px wrap with one slow radar sweep (9s per turn), 40px small, 160px on the TV. States: a 4px amber ring for warning; a red ring, bigger glow and a fast pulse (1.1s) for critical; brightness follows his voice while he talks. All animation stops under `prefers-reduced-motion`.

## Do's and Don'ts

### Do:
- **Do** keep HAL's eye the brightest, largest element on Home and on HAL's TV screen.
- **Do** put content on glass (translucent fill, backdrop blur, 1px rgba(255,255,255,.12) border, top highlight) over the Ember Ground (#0a0405).
- **Do** set labels, numbers, sizes and codes in JetBrains Mono, and HAL's sentences in italic Plus Jakarta Sans.
- **Do** use status colours only for meaning: OK Green #34D399, Warning Amber #FBBF24, HAL Red #FF2A1F, and Usenet Blue #60A5FA for streams.
- **Do** show where something plays from with the USENET or ON YOUR PC chip.
- **Do** keep text inputs at 16px or larger on the phone.
- **Do** stop every animation under `prefers-reduced-motion`.
- **Do** move the legacy teal NZB Command Center page (mobile_page.py) toward this system when it is next reworked.

### Don't:
- **Don't** add busy background motion: no drifting embers, sparks or waveforms. Only HAL's eye and the radar sweep move.
- **Don't** let anything other than HAL's eye and the primary action glow red.
- **Don't** use colour decoratively: no extra accent hues without a status meaning.
- **Don't** set HAL's words in mono or in all caps.
- **Don't** use opaque flat cards or sharp corners on the HAL screens.
- **Don't** extend the teal palette (#2DD4BF on #060D10) to new screens: it is legacy.
