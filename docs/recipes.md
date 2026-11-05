# Recipes

The page-building notes I keep for myself, published here in prose. They came out of the teardown in
[`teardown.md`](teardown.md) — fourteen sites, measured, 2026-08-30 — and they are a list of starting
points rather than rules. I am not a web designer; this is what I have found works and why, and it
changes as I learn.

## The boilerplate I start every page from

Five rules, in the order I apply them. Each one exists because something went wrong without it.

1. **A border-box reset.** `*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }`
   Widths that included padding and borders were the single most common source of layouts that
   looked right in one place and wrong in another.
2. **A `:root` token header.** Palette, type scale, spacing on a strict 4px grid, radii and easing,
   all as CSS variables. Changing one value then changes the whole page, which is the difference
   between fiddling and designing.
3. **Flex and grid for alignment.** Magic margins and baseline-dependent inline layouts do not
   survive contact with real content. Ruby on Rails carries its whole design on colour and type with
   no motion budget at all — see [`teardown.md`](teardown.md#3-ruby-on-rails--rubyonrailsorg) — and
   the alignment still reads cleanly because nothing is positioned by eye.
4. **An explicit `line-height` on the body**, around 1.5–1.6. This one is specific to mixing Chinese
   and Latin text: the two scripts have different baselines and x-heights, and without a stated
   line-height the paragraphs drift.
5. **One file where it can be one file.** Inline CSS and JS, no build step. A single HTML file that
   opens by double-click is a deliverable; a project that needs `npm install` is a project.

[`../boilerplate/starter.html`](../boilerplate/starter.html) is those five rules written out as a
runnable empty page, and [`../boilerplate/README.md`](../boilerplate/README.md) explains each one at
more length.

## Palettes, ready to paste

Hex values counted in those sites' CSS. The values are theirs; the grouping into moods, and the
names of the moods, are mine.

| Mood | Tokens | Source site |
| --- | --- | --- |
| Sci-fi terminal | `#000` bg, `#fff` text, `#0f0` accent, `rgba(255,255,255,.5)` lines | Earth Eclipsed |
| Dev-doc discipline | `#d30001` brand, `#261b23` ink, `#5a5153` body, 8px radii, 18px body | Ruby on Rails |
| Editorial neutral | `#efece6` bone bg, `#b7a78f` taupe | Packabo |
| Warm empathy | `#f7c455 #d29112 #dd4f5d #fcf0ea` | Understanding Neurodiversity |
| Agency red/black | `#f35422` on `#050505` | DD.NYC |
| Calming pastel | `#b9e7de #ffd05b #40d39c #b9e2f8 #ffc5c8` on `#32373c` | Guía Cardíaca |
| Video-energy dark | `#f32a72` + `#6b41f6` on `#251b4a` | IVS.tv |
| Day/night duo | `#feb19a` ⇄ `#9d8cd5` (two CSS variables, swapped on a toggle) | Pencilvania |

## Motion recipes, cheapest first

I work down this list and stop at the first rung that can express the effect.

1. **CSS-only hovers and transitions.** The first rung, and often the last one needed.
2. **A video hero.** `<video autoplay muted loop playsinline>`, a gradient scrim for text
   legibility, and a pause control. The scrim and the pause control are part of the recipe, not
   polish added later.
3. **Scroll reveals.** `IntersectionObserver` plus `translateY(32px)` and an expo easing. No library
   needed for something this small.
4. **A single-variable state machine.** The pattern I rate highest: one CSS variable as the size
   axis, flipped by `data-state` classes, with 2s transitions. No keyframes, and no JavaScript
   per property. Earth Eclipsed drives a whole player this way.
5. **A cursor lerp.** `pos += (mouse - pos) * 0.12` on a rAF loop, a dot that tracks and a ring that
   trails, expanding over hover targets. For low-prominence detail only — it gets in the way of
   reading.
6. **SVG scrollytelling chapters.** The illustration is the structure and the scenes are
   full-screen. This is the most expensive of the six in time, and the one that has produced the
   best result so far.
7. **Audio-reactive canvas.** Web Audio `AnalyserNode` feeding particles, paused on
   `visibilitychange`.
8. **A draggable world, or a lateral-only narrative** (`scroll-snap-type: x mandatory`). Worth it
   only when the concept asks for it.

### The vendored libraries

Rungs 3 and 4 in the ladder above are the ones with pinned copies in this repository. GSAP 3.15.0
(`gsap/`, core plus ten plugins) and Lenis 1.3.26 (`lenis/`) sit under [`../vendor/`](../vendor/),
with [`../vendor/README.md`](../vendor/README.md) recording the versions and the licences and
[`../vendor/selftest.html`](../vendor/selftest.html) proving the whole set loads off disk with plain
`<script src>` tags. No build step, so single-file pages do not depend on a CDN.

GSAP earns its place only when CSS and `IntersectionObserver` genuinely cannot express the effect,
and Lenis only when the feel of scrolling itself is the point. The procedure, the
plugin-registration trap, the Lenis-and-ScrollTrigger handshake and the verification loop are in
[`gsap-notes.md`](gsap-notes.md).

The inventory of what was evaluated and rejected, and why, is in
[`toolkit-choices.md`](toolkit-choices.md).

## Design principles I took from the teardown

- **Restraint is the luxury signal.** The most expensive-looking sites in the set — Packabo and Ruby
  on Rails — use the fewest effects. One or two motion moments per page beats constant animation.
- **One concept per site.** A single idea executed fully is worth more than ten half-ideas.
- **Type discipline.** One body size dominates (18px on Ruby on Rails), display steps sit at 2.5× the
  body size or more, and the mono font is reserved for code and data.
- **One Easter egg per site.** State-flipping (a hidden day/night mode), behind a plain control that
  invites the press rather than a hidden gesture.
- **Palette is emotion.** The feeling gets chosen first and the tokens second.
- **Accessibility is part of the design.** A pauseable video, no autoplay sound, and
  `prefers-reduced-motion` respected. Skipping it has produced the worst bug I have hit so far —
  content that vanished entirely with motion turned off, described in
  [`gsap-notes.md`](gsap-notes.md#pitfalls).

## Where the rest of it lives

| File | What is in it |
| --- | --- |
| [`teardown.md`](teardown.md) | the fourteen sites, measured, with per-site notes |
| [`gsap-notes.md`](gsap-notes.md) | the GSAP and Lenis procedure, pitfalls, and how to verify a page animated |
| [`toolkit-choices.md`](toolkit-choices.md) | what was adopted, what was rejected, and the reasons |
| [`owner-todos.md`](owner-todos.md) | the open items that need me rather than another edit |
