# Design teardown — fourteen HTML sites

**Source article:** <https://blog.hubspot.com/website/html-websites> — "14 Stunning HTML Websites"
by Colin Newcomer, updated 05/14/25. The list of sites is the article's; the measurements below are
mine.
**Measured:** 2026-08-30 — pages fetched and their CSS parsed with a script I drove.
**Why these notes exist:** I am learning this, and the notes are the artifact of the learning. Each
example is reduced to the design tokens I could count and the techniques I could try to reuse.

Sites marked ⚠ could not be fetched live. All three failed with a TLS handshake error on my
network, so their notes come from the article's commentary and carry no measurement at all. Read
those three as conceptual, and re-run them from another network when there is a chance.

---

## What the article itself argues

This is my paraphrase of the article's own framing, not its text.

1. Plain HTML and CSS go further than people assume. Ruby on Rails' site needs no JavaScript for its
   hover effects, and Packabo looks `"technically complex"` while being mostly HTML and CSS — its
   own wording, in quotation marks.
2. Native media elements carry the immersion: `<video>` on IVS.tv, Caffeine Post and Adidas;
   `<audio>` on Ayako Taniguchi, Earth Eclipsed and Guía Cardíaca; `<canvas>` on Dumpling Delivery
   and Pencilvania; inline SVG on Understanding Neurodiversity and Guía Cardíaca.
3. Concept beats stack. Pencilvania is a draggable canvas of adoptable dogs; the idea earned the
   Awwwards mention, not the technology. Joshua's World shows a skill by *being* the skill — you
   ride a bicycle through the portfolio.
4. Microsites work as structured storytelling. Adidas "Make Your Move" forces a linear path with no
   vertical scroll, and Guía Cardíaca sequences animated SVG cards by stage of the patient journey.
5. Small delights compound. DD.NYC's cursor-following cross-lines and its "Don't press this heart"
   control that flips a hidden dark mode.

---

## Per-example analysis

### 1. Packabo — packabo.com

- **Stack:** Webflow; GSAP and jQuery present; 10 inline SVGs; no video or audio.
- **Palette (measured):** warm bone `#efece6`, taupe `#b7a78f` — muted, editorial, "paper" neutrals.
- **Shape:** radii around 8px. 4 inline `<style>` blocks, which is a Webflow pattern.
- **What I would reuse:** animated text reveal, custom cursor, moving imagery — all reachable with
  CSS transforms plus GSAP. The expensive feel comes from restraint: a neutral palette, generous
  whitespace, one or two motion moments rather than constant animation.
- **Recipe:** bone background → oversized display type → a single accent motion (a text mask reveal
  on load) → a custom cursor dot that scales over hover targets.

### 2. Joshua's World — joshuas.world ⚠ unverified

- **Stack (per the article):** plain HTML content plus JavaScript interactivity, with a Sanity CMS
  backend.
- **Techniques:** gamified navigation — the visitor rides a bicycle through a world map to visit projects.
  Portfolio as experience.
- **Recipe:** a persistent world canvas or map → keyboard and scroll drive lateral travel → projects
  are landmarks rather than thumbnails. The transferable part is any portfolio where the journey
  demonstrates the creator's discipline.

### 3. Ruby on Rails — rubyonrails.org

- **Stack:** hand-coded, one 81KB stylesheet, **no JavaScript needed for the design**. Custom fonts:
  **Calibre** (sans, body) and **IBM Plex Mono** (code).
- **Palette (measured):** signature red `#d30001` (59 uses — headings and buttons), near-black plum
  `#261b23` (57), white (55), warm gray text `#5a5153`, blush neutrals `#f0e7e9`, and code-theme
  pastels for syntax highlighting (`#f8f8f2`, `#fff5ab`, `#9decfc`, `#d0ff71`, `#cfb7fd`).
- **Type scale (px):** 12, 13, 14, **18 (body, 25 uses)**, 21, 23, 24, 26, 28, 31, 32, 36, 39, 42,
  47. Roughly a 1.3 ratio, and one body size dominates.
- **Shape:** radii 3, 4, 6, **8 (most common)**, 10, 12, 22 (pill buttons), 999 (full pills).
- **What I would reuse:** CSS-only hover effects, with interest created by colour and type rather
  than motion. Red headings on a neutral body give an instant brand; reserving the mono font for
  code creates a developer-credibility texture.
- **Recipe:** the discipline doc-site pattern — 18px body, one brand colour on headings and buttons,
  mono for code, 8px radii, and no animation budget. This is the baseline I now start from.

### 4. Understanding Neurodiversity — projectlima.co/neurodiversity

- **Stack:** 78 inline SVGs (illustration-driven), 4 `<audio>` elements, one 1.3MB page.
- **Palette (measured, warm and organic):** golden yellow `#f7c455` (83 uses), amber `#d29112`,
  coral red `#dd4f5d`, deep red `#c72e3c`, burnt orange `#cc4b14`, cream `#fcf0ea`, blush `#f7d8ce`,
  soft yellow `#ffd77f`. A sunset and terracotta system — warm reads as human and empathetic.
- **What I would reuse:** SVG illustration as the *structural* medium rather than decoration;
  screen-by-screen transitions with animated graphics; music and sound effects layered under
  narration; copy treated as experience design.
- **Recipe:** the scrollytelling chapter pattern — a full-screen SVG scene → a transition animation →
  an audio cue → a minimal text overlay. A warm duotone palette carries the emotion, and no
  photography is needed.

### 5. Show Heroes / IVS — ivs.tv

- **Stack:** Tailwind CSS (I found `--tw-*` variables in the stylesheet), Google font **Barlow Semi
  Condensed** at weights 300/400/700/800/900 — a condensed grotesque, tall and punchy.
- **Palette (measured):** hot pink `#f32a72` (10 uses), violet `#6b41f6` (9), deep indigo `#251b4a`,
  white. Pink and violet on dark reads as video-energy branding.
- **Type scale:** 24px, 1.5rem, 2.25rem, .875rem — few sizes, driven by the headline.
- **Shape:** 4px radii plus 9999px pills.
- **What I would reuse:** a `<video autoplay muted loop playsinline>` element as a full-width hero
  background, with overlaid text and a gradient scrim for legibility, and a gradient transition that
  pulls the eye into the scroll.
- **Recipe:** video hero = the video element + `linear-gradient(rgba(0,0,0,.4), transparent)` over
  it + a condensed 800-weight headline. The pause control and the muted default are the conditions
  that make a background video acceptable, not extras.

### 6. Caffeine Post — caffeinepost.com ⚠ unverified

- **Techniques (per the article):** a video-as-thumbnail grid, where every work sample is a
  `<video>`; hovering plays a looped preview, clicking opens the full preview with sound; category
  filtering.
- **Recipe:** a portfolio grid where `onmouseenter` plays the video and `onmouseleave` pauses it and
  resets `currentTime`. Plain HTML video elements, no embeds. Opening with a chaotic full-bleed
  montage is a statement of confidence.

### 7. Dumpling Delivery — dumplingdelivery.mailchimp.com

- **Stack:** a 5KB shell page with everything in a WebGL/canvas game (I detected a WebGL context).
  A Mailchimp brand microsite: nine holes of mini-golf to deliver dumplings.
- **What I would reuse:** the microsite as a game, with the canvas doing all rendering and
  JavaScript driving the physics. The article's own caveat is the load on slow connections, which is
  a real budget item.
- **Recipe:** when the deliverable *is* play — a shell HTML page, one canvas, and an asset preloader
  with progress. Keeping the HUD on the canvas too avoids mixing DOM UI into the game area.

### 8. Make Your Move (Adidas) — herzo.adidas-group.com ⚠ unverified

- **Techniques (per the article):** linear, lateral storytelling — it opens with HTML5 video, then an
  image slideshow, with **no vertical scroll at all**.
- **Recipe:** a constrained-path narrative using `scroll-snap-type: x mandatory`, one scene per
  viewport width, video intro → stills → call to action. It suits case-study walkthroughs where the
  order is the argument.

### 9. Ayako Taniguchi — ayakotaniguchi.jp

- **Stack:** Google font **Open Sans** at 300/400 only (light and airy), 2 `<canvas>` elements,
  audio-driven.
- **What I would reuse:** each music sample is visualised by an interactive canvas that reacts to the
  audio *and* to the cursor, and the music pauses when the window loses focus — a small piece of
  respect handled through `document.visibilitychange`.
- **Recipe:** audio-reactive visuals = Web Audio `AnalyserNode` frequency bins driving canvas
  particles, with cursor position as a second input. The palette stays minimal so the sound carries
  the colour.

### 10. Earth Eclipsed — eartheclipsed.com

- **Stack:** WordPress theme (Sage build, 61KB CSS); custom fonts **Pano** (sans) and **Autoscape**
  (mono/display); D3 present.
- **Palette (measured):** near-total **black `#000` (19 uses) + white (26) + matrix green `#0f0`
  (28)**, with amber `#ffc600` and grays. A dark sci-fi system.
- **Design tokens (extracted):** `--color-text:#fff; --color-bkg:#000;
  --color-line:rgba(255,255,255,.5); --color-hover:#787878; --color-outline:#707070;
  --subcolor:#a0a0a0`. The signature pattern is a **state machine through CSS variables**:
  `.planet-wrap` switches `--planet-size` (55vh → 80vh → 16vh → 9vh) per state
  (`player`/`selected`/`off1`..`off4`), with 2s–3s transitions between states. Type scale 10–82px,
  with large display steps at 42, 60 and 82.
- **What I would reuse:** a circular progress-bar player over a looping video globe, where the whole
  UI is one component with state classes, sized by a single variable.
- **Recipe:** the single-variable component pattern — define one CSS variable as the size axis, drive
  it with state classes, and transition everything from it.

### 11. Pencilvania — pencilvania.stutpak.com

- **Stack:** tiny (16KB), a system font stack (`ui-sans-serif, system-ui…`), 2 inline SVGs, 1 style
  block. No frameworks.
- **Palette (measured):** a **day/night duo** — `--color-day:#feb19a` (peach) and
  `--color-night:#9d8cd5` (lavender), plus mint `#9bd4d7`. Two tokens carry the whole theme.
- **What I would reuse:** a draggable canvas town that is updated daily from real data (adoptable
  dogs), with a bark sound effect on selection. Concept-first minimalism.
- **Recipe:** a draggable world = pointer events translating a canvas container, with momentum
  optional; day/night theming through two CSS variables swapped on a toggle. The daily data update
  is the engagement hook.

### 12. Sosai Mas Oyama — mas-oyama.com

- **Stack:** Wix — 1.4MB of HTML, a React runtime, 37 style blocks, 256 transitions and 252
  transforms, which is the platform's signature. Fonts: the Helvetica Neue family, Madefor and
  Avenir. Brand colours: Wix blue `#116dff`, red accent `#e84a43`, brown `#b06027`, on black and
  white.
- **Type scale:** 10–58px across about 20 discrete sizes. That is the opposite of Ruby on Rails'
  discipline, and it is a platform default rather than a decision someone made.
- **Spacing:** dominated by 0/4/6/7/10/12/20/24/25/50px — a rough 4px grid with outliers.
- **What I would reuse (per the article):** atmosphere from web textures, gradients, parallax and a
  full-screen animated background, with deep historical storytelling. The design intent —
  mastery and harmony, a dojo aesthetic — comes through.
- **Recipe, rebuilt without the payload:** parallax as `transform: translateY(scrollY * factor)` on
  2–3 layers at most; texture overlays at low opacity; a full-bleed hero. The measured style is
  worth keeping; the 1.4MB document carrying it is not, and a hand-written page reaching the same
  look would be a fraction of the size. That is an inference about the build, not a measurement of
  the design, which I like.

### 13. DD.NYC — dd.nyc

- **Stack:** WordPress, Google font **Manrope** (geometric sans), GSAP + ScrollMagic + AOS + jQuery,
  20 inline SVGs.
- **Palette (measured):** signature **vermilion `#f35422`** on near-black `#050505`/`#383838` plus
  white. The classic New York agency red and black.
- **What I would reuse:** cross-lines and a headline that follow the cursor, subtly enough not to
  annoy; the "Don't press this heart" control that flips a hidden dark mode; and playful branded
  buttons, down to the send button.
- **Recipe:** a cursor-follow detail as a lerp loop (`pos += (mouse - pos) * 0.08`) on a
  low-prominence element, plus one hidden state-flip per site at most. The personality lives in the
  microinteractions, not in the hero.

### 14. La Guía de Cirugía Cardíaca — guiacirugiacardiaca.com

- **Stack:** WordPress 6.9.7 rendered static (Simply Static), GSAP + jQuery, 1 audio element, inline
  SVG cards.
- **Palette (measured, pastel-medical):** mint `#b9e7de`, yellow `#ffd05b`, green `#40d39c`, sky
  `#b9e2f8`, pink `#ffc5c8`, lavender `#bc98cb` and teal `#4799ae` on dark slate `#32373c`. Soft
  pastels read as calming for anxious patients, which is palette-as-UX.
- **Shape:** 9999px pills — friendly and soft.
- **What I would reuse:** animated SVG cards sequenced by stage of the patient journey (diagnosis →
  surgery → home), scroll and cursor effects, and audio episodes for auditory learners. The
  information architecture mirrors the reader's emotional timeline.
- **Recipe:** a card-sequence explainer — one SVG card per stage, GSAP scroll-triggered reveals, a
  pastel per stage for colour coding, and audio per card as an option.

---

## Cross-site synthesis

### Palettes that work (measured, ready to paste)

| Mood | Tokens | From |
| --- | --- | --- |
| Editorial neutral | `#efece6` bg, `#b7a78f` accent, ink text | Packabo |
| Dev-doc discipline | `#d30001` brand, `#261b23` ink, `#5a5153` body, 8px radii | Ruby on Rails |
| Warm human/empathy | `#f7c455`, `#d29112`, `#dd4f5d`, `#fcf0ea` | Understanding Neurodiversity |
| Sci-fi terminal | `#000` bg, `#fff` text, `#0f0` accent, `rgba(255,255,255,.5)` lines | Earth Eclipsed |
| Agency red/black | `#f35422` on `#050505` | DD.NYC |
| Calming pastel set | `#b9e7de #ffd05b #40d39c #b9e2f8 #ffc5c8` on `#32373c` | Guía Cardíaca |
| Video-energy dark | `#f32a72` + `#6b41f6` on `#251b4a` | IVS.tv |
| Day/night duo | `#feb19a` ⇄ `#9d8cd5` | Pencilvania |

### Type pairings observed

| Pairing | Shape | Site |
| --- | --- | --- |
| Calibre + IBM Plex Mono | sans body, mono for code | Ruby on Rails |
| Manrope | one geometric family across its weight range | DD.NYC |
| Barlow Semi Condensed 300–900 | condensed display | IVS.tv |
| Open Sans 300/400 only | light and minimal | Ayako Taniguchi |
| Pano + Autoscape | custom display plus custom mono | Earth Eclipsed |

Three rules of thumb that fell out of the counts, and that I treat as inferences rather than rules:

- One body size dominates. Ruby on Rails runs 18px 25 times while the whole scale has fifteen sizes.
- Display steps sit at least 2.5× the body size. Ruby on Rails goes 47 against 18; Earth Eclipsed 82
  against 15.
- Mono is for code and data only. That reservation is what makes a mono-accented page read as
  documentation rather than as a terminal.

### Motion techniques ranked by effort against impact

1. **CSS-only hovers and transitions** (Ruby on Rails) — free, and worth doing before anything else.
2. **Video hero with a gradient scrim** (IVS.tv) — one `<video>` element, large presence. Muted,
   looping, `playsinline`, with a pause control.
3. **Scroll-triggered reveals** (Guía Cardíaca, DD.NYC through AOS/GSAP) — GSAP `ScrollTrigger`, or
   CSS `animation-timeline: view()`.
4. **Single-variable state machine** (Earth Eclipsed) — the most reusable architecture I saw.
5. **Cursor-follow lerp** (DD.NYC, Packabo) — about 10 lines of JS, low prominence only.
6. **SVG scrollytelling chapters** (Understanding Neurodiversity) — illustration as structure.
7. **Audio-reactive canvas** (Ayako Taniguchi) — Web Audio `AnalyserNode` driving particles.
8. **Draggable world** (Pencilvania; Joshua's World ⚠) — pointer events plus translate; the concept
   carries it.
9. **Full canvas/WebGL game** (Dumpling Delivery) — the highest cost, and only when play is the
   message.
10. **Lateral-only narrative** (Adidas ⚠) — `scroll-snap-type: x`, for when sequence is the point.

Two of the ten come from the unverified sites, so those two lines are the article's description
rather than my measurement.

### Structural lessons

- **Budget discipline is what reads as expensive.** Packabo and Ruby on Rails — the two I would call
  the most expensive-looking — use the fewest effects.
- **One concept per site.** Each example that stuck with me has a single idea executed fully: ride
  the world, drag the town, follow the journey.
- **Accessibility shows up in the wild, so it is not optional.** A pauseable video, no autoplay
  sound, and audio that pauses on tab blur, as Ayako Taniguchi does.
- **Easter eggs:** one per site at most, state-flipping (a dark mode), behind a plain control that
  invites the press.
- **Palette is emotion.** Warm sunset for empathy, pastel for calm, green on black for sci-fi, red
  for brand energy. The feeling comes first and the tokens second.

---

## What I still want to build

- [ ] A video hero with a scrim and a pause control (the IVS.tv recipe).
- [ ] The single-variable state machine as a reusable component (the Earth Eclipsed recipe) — useful
      for players, viewers and steppers.
- [ ] GSAP scroll-reveal cards (the Guía Cardíaca recipe).
- [ ] The cursor-lerp follower (the DD.NYC recipe), with the prominence adjustable.
- [ ] The eight palettes above as copy-paste token blocks.
- [ ] A scrollytelling SVG chapter (the Understanding Neurodiversity recipe), as a portfolio piece.
- [ ] Re-verify the three unreachable sites — joshuas.world, caffeinepost.com and
      herzo.adidas-group.com — from another network.
