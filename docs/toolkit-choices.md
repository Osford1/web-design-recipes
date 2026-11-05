# Animation toolkit — what I reach for, and why

Written 2026-09-27. This is the inventory and the verdicts, recorded so the decisions do not get
re-litigated in six months and so anyone reading can see the reasoning rather than only the choice.

## The rule behind the verdicts

> A library earns its place when it owns a capability nothing already in the toolbox covers. A
> library that duplicates something already there becomes a linked source at most, or gets left out.

All four candidates below are animation libraries, so the question for each one was narrower: does it
do something CSS, `IntersectionObserver` and the existing tooling cannot? Two of them did.

## Reach-for order, cheapest first

1. **CSS transition and hover.** Always the first attempt.
2. **`IntersectionObserver` + transform.** Scroll reveals with no library at all.
3. **GSAP.** Timelines, sequences, scroll-driven work, SVG motion. The procedure and the pitfalls are
   in [`gsap-notes.md`](gsap-notes.md).
4. **Lenis.** Only when the feel of the scrolling itself is the point.
5. **R3F / three.js.** When depth or 3D geometry is the point.

The restraint rule sits above all five: one or two motion moments per page, not constant animation.

## Verdicts

| Tool | Verdict | What it is for | Where |
| --- | --- | --- | --- |
| **GSAP 3.15** | Adopted — asset plus a notes doc | timelines, ScrollTrigger, SVG (DrawSVG/MorphSVG/MotionPath), text (SplitText), Flip | [`../vendor/gsap/`](../vendor/gsap/), [`gsap-notes.md`](gsap-notes.md) |
| **Lenis 1.3.26** | Adopted — asset | smooth scroll that leaves native scroll, sticky positioning and accessibility working | [`../vendor/lenis/`](../vendor/lenis/) |
| **React Bits** | Source, pulled per project | copy-paste motion components for React deliverables | linked below, nothing vendored |
| **Vanta.js** | Rejected | — | reason below |

### GSAP — the thing that changed

Since Webflow acquired GreenSock, **GSAP 3.13 in April 2025 made every plugin free**, including for
commercial use. SplitText, MorphSVG, DrawSVG, MotionPath, Draggable, Inertia, Flip and ScrollSmoother
were Club GreenSock plugins, $99 a year, until then. That is the whole reason this moved from "skip"
to "adopt".

The licence is GSAP's own Standard Licence — free to use, not MIT. Blog posts saying "MIT" are
loose, and the package metadata has been wrong about it; the licence text itself is the authority,
and it is quoted in [`../vendor/gsap/LICENSE.md`](../vendor/gsap/LICENSE.md).

Why it is genuinely useful for the work I do, rather than only for marketing pages:

- **DrawSVG** — a diagram drawing itself. Teaching widgets, schematics.
- **MotionPath** — moving something along a path: a trajectory, a tool path, a cable route.
- **SplitText** — kinetic typography.
- **ScrollTrigger** — long reports or landing pages that reveal deliberately.

The worked page that puts it all together is [`../demos/scroll-story/`](../demos/scroll-story/).

### Lenis — clears the accessibility bar

Lenis interpolates the scroll position itself, which is a different job from scroll reveals. Native
scroll stays underneath, so `position: sticky`, anchor links and accessibility keep working.

The detail that made it acceptable here: **it honours `prefers-reduced-motion` by default** —
smoothing off, programmatic scrolls instant, and the preference picked up live. Most scroll libraries
get that wrong. Opting out takes `respectReducedMotion: false`, which I do not set.

Known limits, so they are not rediscovered later: no CSS scroll-snap without the separate
`lenis/snap` package; iframes break it; nested scroll containers need `data-lenis-prevent` or a
`prevent` function; Safari caps at 60fps.

**It also owns the scroll position, which breaks programmatic jumps.** `window.scrollTo()` gets
snapped back on Lenis's next frame — a silent no-op that looks like a broken page in a headless
capture. The working form is `lenis.scrollTo(y, {immediate: true})`, with the instance exposed as
`window.__lenis` so navs, deep links and verification scripts can reach it. The scroll-story demo
does exactly that.

### React Bits — a source, not a dependency

An open-source collection of motion components. The language and styling are set on the site, then
copy the source or install a single component with its CLI; it is explicitly not a library that gets
pulled in whole. Many of its components depend on GSAP, so it sits downstream of that decision.

Its caveats are worth keeping: React only, so it serves the React deliverables rather than the plain
single-file HTML ones; and its own guidance is no more than two or three components per page, which
matches the restraint rule above. Pulled per project rather than bulk-downloaded.

<https://reactbits.dev>

### Vanta.js — rejected, with the reason

This was not a taste decision, it was a technical conflict. Vanta dates from 2017 and its setup docs
still pin **three.js r134** with the global `three.min.js` build. Current three.js is ESM-only and
ships no UMD build, and the 3D work here is on a much newer three. Adopting Vanta means shipping a
second, ancient copy of three.js alongside the current one — the exact duplicate-library problem
that import-map `?external=` exists to avoid.

Second reason: Vanta's effects are decoration, and a bespoke animated background is a short piece of
R3F work, which there is already a documented path for. Its predefined effects also read as dated.

If it is ever reconsidered, the trigger would be wanting a decorative background that a
non-technical person could drop in with no code. That has not come up.

## Not evaluated

Rive, Lottie, Spline, Motion (Framer Motion), Theatre.js and anime.js. GSAP plus Lenis covers
everything identified above; they get revisited only if a specific need appears — Rive for designed
character animation, Spline for a 3D scene someone else authors.

## Vendored copies

[`../vendor/`](../vendor/) holds GSAP 3.15.0 (core plus ten plugins) and Lenis 1.3.26 as pinned
minified files, with a [`selftest.html`](../vendor/selftest.html) proving the set loads from disk and
a [`README`](../vendor/README.md) recording the versions, the licences and the SplitText false
negative. They are there so offline single-file pages can load them with plain `<script src>` tags
and no build step.

three.js and Vanta.js are named above because the decisions refer to them, but neither is vendored
or shipped here — their licences are recorded in [`../CREDITS.md`](../CREDITS.md) anyway, since the
verdicts quote them.
