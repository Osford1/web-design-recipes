# web-design-recipes

**A measured study of fourteen websites, turned into recipes — an offline starter page, two runnable
demos, and the notes behind every choice, written for people learning web design who would rather see
the counts than the adjectives.**

I am a mechatronics student, not a web designer. In August 2026 I read a listicle of fourteen
"stunning HTML websites", then went and measured them — fetched each page, parsed its CSS, and
counted how often every colour, font size and corner radius was actually used. This repo is those
notes, the small system I built out of them, and two pages that run the recipes.

## Status

Learning in public, still growing. The site measurements are dated 2026-08-30; the toolkit choice
and the vendored versions are dated 2026-09-27. The counts are real; the design opinions are a
beginner's. If something here is wrong, naive or out of date, an issue is the fastest way to tell
me — being corrected is the main reason this is public.

## Open the demos

Open these right now — double-click the file, `file://` is enough. No server, no npm install, no
CDN, no network:

| File | What it is |
| --- | --- |
| `demos/motion-lab/index.html` | design tokens, a one-variable state machine, a cursor follower, one Easter egg |
| `demos/scroll-story/index.html` | a scroll-driven SVG explainer: a diagram that draws itself, a trajectory that lags |
| `vendor/selftest.html` | proof the vendored GSAP and Lenis copies load straight off disk |

## How I measured this

I fetched each of the fourteen pages, parsed the CSS it shipped (inline `<style>` blocks and any
linked stylesheets), and counted how many times each hex value, `font-size` and `border-radius`
appeared in the declarations. Fetched 2026-08-30.

Eleven of the fourteen were fetched live. Three failed with a TLS handshake error on my network —
joshuas.world, caffeinepost.com and herzo.adidas-group.com. Those three carry no measurement at
all: their entries are the article's commentary, and they stay marked ⚠ unverified everywhere they
appear. Re-running them from another network is still open.

<!-- TODO(owner): re-fetch joshuas.world, caffeinepost.com and herzo.adidas-group.com from a network
     without the TLS handshake failure, then replace the article-only entries with measured counts
     and drop the ⚠ markers. Why: three of fourteen sites currently carry no measurement. -->

A count here is occurrences of a value in a stylesheet, not rendered pixels and not visual
prominence. A colour used once on a hero can matter more than one used 59 times in a footer. The
number is a fact about the CSS; the inference from it is mine.

I kept no raw page snapshots. No site's markup, stylesheet, image or font file is copied into this
repo — the counts are the durable artifact, and the source files are theirs.

## Measured palettes

These are hex values I counted in those sites' CSS, grouped by mood. The values are theirs; the
grouping, and the names for the moods, are mine.

| Mood | Tokens | Source site |
| --- | --- | --- |
| Editorial neutral | `#efece6` background, `#b7a78f` accent | Packabo |
| Dev-doc discipline | `#d30001` brand, `#261b23` ink, `#5a5153` body, 8px radii | Ruby on Rails |
| Warm human/empathy | `#f7c455`, `#d29112`, `#dd4f5d`, `#fcf0ea` | Understanding Neurodiversity |
| Sci-fi terminal | `#000` background, `#fff` text, `#0f0` accent, `rgba(255,255,255,.5)` lines | Earth Eclipsed |
| Agency red/black | `#f35422` on `#050505` | DD.NYC |
| Calming pastel set | `#b9e7de #ffd05b #40d39c #b9e2f8 #ffc5c8` on `#32373c` | Guía Cardíaca |
| Video-energy dark | `#f32a72` + `#6b41f6` on `#251b4a` | IVS.tv |
| Day/night duo | `#feb19a` ⇄ `#9d8cd5` (two CSS variables, swapped on a toggle) | Pencilvania |

## Type and shape

Ruby on Rails shipped the most disciplined type scale in the set: fifteen sizes from 12px to 47px on a
rough 1.3 ratio, with one body size — 18px, 25 uses — dominating. Its radius set ran 3, 4, 6, 8,
10, 12, 22 and 999px, and 8px was the most common. Three things I took from that, each marked as my
inference rather than a rule:

- One body size carries the page. Display steps then read as deliberate because they sit at least
  2.5× the body size (Ruby on Rails 47 vs 18; Earth Eclipsed 82 vs 15).
- Mono is for code and data only. Ruby on Rails reserves IBM Plex Mono for code, which is what
  makes the sans body read as documentation rather than as a terminal.
- A pill radius (999/9999px) signals friendly; 4–8px signals precise. Guía Cardíaca uses pills,
  Ruby on Rails uses 8px, and the two pages feel like they came from different industries.

The five font pairings I saw, with the site each came from:

| Pairing | Shape of the pairing | Source site |
| --- | --- | --- |
| Calibre + IBM Plex Mono | sans body, mono for code | Ruby on Rails |
| Manrope | one geometric family, used across its weight range | DD.NYC |
| Barlow Semi Condensed 300–900 | condensed grotesque for display | IVS.tv |
| Open Sans 300/400 | light weights only, two of them | Ayako Taniguchi |
| Pano + Autoscape | custom display sans + custom mono | Earth Eclipsed |

No font file ships here. These are the names I read out of those sites' CSS.

## Motion, cheapest first

The ladder I now work down. I start at the top and drop a rung only when the one above it cannot
express the effect.

| Rung | Reach for this when |
| --- | --- |
| CSS transition / hover | layout state changes, colour, opacity, transform. Zero JavaScript. |
| IntersectionObserver + transform | something should appear once as it enters the viewport. About 10 lines, no library. |
| GSAP | a sequence with more than one beat, SVG path drawing, or scroll-scrubbed progress. |
| Lenis | the feel of scrolling itself is the point. It interpolates the scroll position; it is not a reveal library. |
| three.js / R3F | depth or 3D geometry is the point. Nothing in this repo uses it. |

Rungs 3 and 4 are the ones with vendored copies here. The procedure, the plugin-registration trap
and the verification loop are in [`docs/gsap-notes.md`](docs/gsap-notes.md); the reasoning behind
what was adopted and what was rejected is in [`docs/toolkit-choices.md`](docs/toolkit-choices.md).

### The ten techniques, ranked

Each line names the technique, what it cost, and the site it came from. Two of the ten — the
lateral narrative and the draggable world — come from sites marked ⚠ unverified, so those two
lines are the article's description rather than my measurement.

1. CSS-only hovers and transitions — free, no library (Ruby on Rails).
2. Video hero with a gradient scrim — one `<video>` element, large presence (IVS.tv).
3. Scroll-triggered reveals — `ScrollTrigger`, or CSS `animation-timeline: view()` (Guía Cardíaca, DD.NYC).
4. Single-variable state machine — one CSS variable as the size axis, flipped by state classes (Earth Eclipsed).
5. Cursor-follow lerp — about 10 lines, low prominence only (DD.NYC, Packabo).
6. SVG scrollytelling chapters — illustration as the structure, not decoration (Understanding Neurodiversity).
7. Audio-reactive canvas — Web Audio `AnalyserNode` frequency bins drive particles (Ayako Taniguchi).
8. Draggable world — pointer events translate a container (Pencilvania; Joshua's World ⚠ unverified).
9. Full canvas/WebGL game — highest cost, only when play is the message (Dumpling Delivery).
10. Lateral-only narrative — `scroll-snap-type: x mandatory`, used when sequence is the point (Adidas "Make Your Move" ⚠ unverified).

## The boilerplate

[`boilerplate/starter.html`](boilerplate/starter.html) is the page I start a build from: a
border-box reset, a `:root` token header (palette, type scale, spacing on a 4px grid, radii,
easing), flex/grid for every alignment, an explicit `line-height` for mixed CJK/Latin text, and one
single file with no imports. It opens in a browser and shows nothing but its own token swatches.

The five rules and why each one exists are in [`boilerplate/README.md`](boilerplate/README.md).

This is new code written from the notes, not lifted from any of the fourteen sites. The token
values are the measured ones above.

## The two demos

Both are single HTML files. Both work offline from `file://`.

### motion-lab

[`demos/motion-lab/index.html`](demos/motion-lab/index.html) runs four of the recipes in one page:
the Earth Eclipsed token header with its single-variable state machine (three buttons and a
clickable orb move one CSS variable, and a 2s transition does the rest), the DD.NYC cursor lerp
(a dot that tracks exactly and a ring that trails it at 0.12 per frame), scroll reveals with an
`IntersectionObserver`, and one Easter egg that flips the page to a light "day" palette.

Two honest notes. The page asks for `IBM Plex Mono` and loads no font file, so it renders in
Cascadia Mono or Consolas — a system mono, not that typeface. And the three cards are filler copy
from my own robotics notes, not design content.

### scroll-story

[`demos/scroll-story/index.html`](demos/scroll-story/index.html) is the worked page: a block
diagram of a parallel feedforward controller that draws itself with `DrawSVGPlugin`, a trajectory
that follows a path with `MotionPathPlugin`, `SplitText` on the hero, `ScrollTrigger` scrub on
every scene, and `Lenis` for smooth scroll. Its own notes are in
[`demos/scroll-story/README.md`](demos/scroll-story/README.md).

![the whole page in one frame](demos/scroll-story/img/shot_fullpage.png)

Section 3 of that page shows an RMS tracking error against the feedforward model used. Those four
numbers — 6.203, 6.160 and 1.131 mrad, and the 5.5× ratio — are **output from a simulation I
wrote**, a single-axis servo model with friction and presliding hysteresis. They are not a bench
measurement, and the page says so in the section itself.

## Reduced motion

Both demos answer `prefers-reduced-motion: reduce`. With it set, `scroll-story` builds no tweens at
all: the diagram is drawn statically, the bars sit at full width, `SplitText` is not applied, and
the trajectory lands at a representative mid-lap lag so the gap the section exists to show is still
visible. `motion-lab` collapses every transition duration and hides the cursor elements.

The rule I took from building this: the static state has to be the final state. In the first
version the bars were only made visible by a tween, so with motion off they disappeared. The fix
was to default to the finished look in CSS and animate *from* the hidden state. `docs/gsap-notes.md`
keeps the rest of what that cost me.

## Verifying a page animated

A page that looks animated in one browser session is not evidence. Both demos carry a seam instead:
`scroll-story` writes one line of state into a hidden `#report` div, `window.__report()` returns it
on demand, and `window.__state()` / `window.__step(n)` call the lag filter directly because
headless Chrome's virtual time starves `requestAnimationFrame`.

Two of those numbers cross-check a library against the maths it replaces, which is what makes them
worth writing down. At the mid-scroll position I checked (`#s2`), the report prints both where
`MotionPathPlugin` put the reference dot, `motionPathDotAt=308.6,280.3`, and where
`path.getPointAtLength(progress × totalLength)` puts it, `mathAt=308.6,280.2` — 0.03 px apart. And the
drawn error gap reads 257.82 px, where the chord formula `2R·sin(Δπ) = 300·sin(0.3291π)` predicts
257.79 px for the same pair of points. The picture is not lying about the number beside it.

Run against the copy in this repo, `demos/scroll-story/index.html` reports `gsap=3.15.0`,
`stCount=5`, `splitChars=23`, `motionPathVsMath=0.00px` at load and `lenis=ok`, with the fail-loud
notice div still hidden. With `--force-prefers-reduced-motion` the same check reports
`reducedMotion=true`, `stCount=1`, `splitChars=0`, and the bars already at
`matrix(1, 0, 0, 1, 0, 0)`. The full table of checks, including the three closed-form comparisons, is
in [`demos/scroll-story/README.md`](demos/scroll-story/README.md).

One caveat on method: a vision pass over a screenshot reads the structure of a diagram well and
digits badly. It caught a real error once — a diagram drawn as a series compensator while the
caption described a parallel structure — and separately misread `6.203`, `160.8` and `3.15.0` as
other numbers. I fix what it says about structure and grep the file for anything it says about
values.

## Vendored libraries

| Library | Version | Licence |
| --- | --- | --- |
| GSAP (core + 10 plugins) | 3.15.0 | **GSAP Standard Licence — free, including commercial use. Not MIT.** |
| Lenis | 1.3.26 | MIT (darkroom.engineering) |

GSAP is under GreenSock's standard "no charge" licence, which is not an open-source licence. One
exclusion applies: it may not be used to build a competing no-code animation tool. The operative
sentences I read, the file header quoted verbatim, and the pinned version are in
[`vendor/gsap/LICENSE.md`](vendor/gsap/LICENSE.md). Lenis is MIT; the minified file
ships no notice of its own, so the verbatim licence text and its copyright line are in
[`vendor/lenis/LICENSE`](vendor/lenis/LICENSE).

Both sets are vendored so the demos keep working from `file://` with no network. There is one copy
of each, at `vendor/`, and the demo pages reach it with a relative path.

Two libraries were deliberately left out. `ScrollSmoother` is not vendored because it is GSAP's
own smooth-scroll and it fights Lenis — one or the other, not both. Vanta.js was evaluated and
rejected; the reasoning, and the full list of what is here and what is not, is in
[`docs/toolkit-choices.md`](docs/toolkit-choices.md) and [`vendor/README.md`](vendor/README.md).

## What is in here

| Entry | What it is |
| --- | --- |
| `README.md` | this file |
| `LICENSE` | MIT for my notes, demos and boilerplate. The files under `vendor/` are licensed separately. |
| `CREDITS.md` | the article, the fourteen sites, and every vendored library with its licence |
| `.gitignore` | editor and OS noise |
| `docs/` | the written notes: `teardown.md`, `recipes.md`, `gsap-notes.md`, `toolkit-choices.md`, `owner-todos.md` |
| `boilerplate/` | `starter.html`, the empty page a build starts from, and the five rules behind it |
| `demos/` | the two runnable pages, each with its own notes |
| `vendor/` | pinned GSAP 3.15.0 and Lenis 1.3.26, plus `selftest.html` |

## What I still want to build

- [ ] A video hero with a gradient scrim and a visible pause control (IVS.tv recipe).
- [ ] The single-variable state machine as a reusable component rather than a demo section.
- [ ] GSAP scroll-reveal cards, sequenced by stage (Guía Cardíaca recipe).
- [ ] A prominence-tunable cursor-follow follower, so it can be dialled down on text-heavy pages.
- [ ] The eight palettes above as copy-paste token blocks.
- [ ] One scrollytelling SVG chapter as a portfolio piece (Understanding Neurodiversity recipe).
- [ ] Still unverified: joshuas.world, caffeinepost.com and herzo.adidas-group.com. A TLS failure
      on my network blocked all three; their entries come from the article only.

## Credits

The site list, and the framing of this whole exercise, comes from **"14 Stunning HTML Websites"**
by **Colin Newcomer**, published on the HubSpot blog and updated 05/14/25:
<https://blog.hubspot.com/website/html-websites>. The selection of sites is the article's, not mine.

The fourteen sites measured: Packabo, Joshua's World ⚠, Ruby on Rails, Understanding Neurodiversity
(projectlima.co), IVS.tv, Caffeine Post ⚠, Dumpling Delivery (Mailchimp), Adidas "Make Your Move" ⚠,
Ayako Taniguchi, Earth Eclipsed, Pencilvania, Sosai Mas Oyama, DD.NYC, and La Guía de Cirugía
Cardíaca. Links and per-site notes are in [`docs/teardown.md`](docs/teardown.md).

Vendored: GSAP 3.15.0 and its ten plugins, under GreenSock's standard licence; Lenis 1.3.26, MIT.
[`CREDITS.md`](CREDITS.md) carries the full list, the licence texts or pointers, and what was named
but not shipped.

## Corrections welcome

I am still learning this, and I am not a web designer — the corrections are the point. Useful issues: a
technique I read wrong, a recipe that no longer works, a licence mistake, a measured number that does
not reproduce, or a better recipe for the same effect. The three unverified sites are the largest known
gap. Everything in [`docs/owner-todos.md`](docs/owner-todos.md) is a gap I already know about.

## Licence

MIT for everything I wrote — see [`LICENSE`](LICENSE). The files under `vendor/` are third-party and
stay under their own licences; `vendor/gsap/LICENSE.md` and `vendor/lenis/LICENSE` state which.
