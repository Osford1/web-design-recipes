# GSAP and Lenis in a single-file page

GSAP is the heavy tool, for when CSS and `IntersectionObserver` genuinely cannot express the effect.
My cadence is **CSS transition → IntersectionObserver + transform → GSAP → Lenis → R3F**, and I try
to reach down one rung rather than start at the bottom.

GSAP 3.13 made every plugin free for commercial use too (SplitText, MorphSVG, DrawSVG, MotionPath,
Draggable, Inertia, Flip), which is what moved it from "skip" to "adopt" for me. The licence is
GSAP's own Standard Licence — free to use, and **not MIT**. Posts and package metadata that describe
it as MIT are loose; the licence text is quoted in full in
[`../vendor/gsap/LICENSE.md`](../vendor/gsap/LICENSE.md).

## Loading

Pinned local copies, no npm and no CDN, working from `file://`:

```html
<script src="../../vendor/gsap/gsap.min.js"></script>
<script src="../../vendor/gsap/ScrollTrigger.min.js"></script>
<script src="../../vendor/gsap/SplitText.min.js"></script>
<script>
  gsap.registerPlugin(ScrollTrigger, SplitText)   // before any animation code
</script>
```

That relative path is what [`../demos/scroll-story/index.html`](../demos/scroll-story/index.html)
uses to reach the shared copies in [`../vendor/gsap/`](../vendor/gsap/) — the demo folders carry no
libraries of their own, so `vendor/` is the single pinned set. The order is not optional:
**core → plugins → `registerPlugin()` → animate**. A plugin that loads before the core attaches to
nothing and fails silently.

For a multi-file project, `npm install gsap` and import the same plugin paths
(`gsap/ScrollTrigger`). The plugin files have to come from the same GSAP release as the core —
mixed releases break in confusing ways.

## Registering plugins, and the false negative

`gsap.registerPlugin(...)` is mandatory when a plugin is imported as a module, because a build
tool's tree-shaking drops an unregistered plugin. Registering twice is harmless. With plain
`<script>` tags GSAP tries to auto-register, and I still call it explicitly so the same page works
either way.

For checking whether a plugin is live, `gsap.core.globals()` lists most of them — but **SplitText is
not listed in 3.13+ even when it is working**. When I checked, `globals()` reported
`SplitText:MISSING` while `new SplitText('#head', {type:'chars,words'})` returned 24 chars from a
four-word heading. The lesson I took: construct the plugin to verify it, and do not introspect
`globals()` for SplitText. The same trap is recorded in
[`../vendor/README.md`](../vendor/README.md).

## The core API, in the order I use it

```js
// the four tweens — to (→ target), from (start at), fromTo (both), set (instant)
gsap.to('.card',  { y: 0,  opacity: 1, duration: 0.6, ease: 'power3.out', stagger: 0.08 })
gsap.from('.hero h1', { y: 32, opacity: 0, duration: 0.8 })
gsap.set('.list', { autoAlpha: 0 })            // autoAlpha = opacity + visibility

// a timeline is the reason to use GSAP: one playhead, sequenced, scrubable
const tl = gsap.timeline({ defaults: { duration: 0.5, ease: 'power2.out' }, paused: true })
tl.to('.step-1', { x: 40 }).to('.step-2', { x: 40 }, '-=0.2')   // overlap by 0.2 s
tl.progress(0.5)          // scrub to the middle — exact, and the pattern I verify with
```

One piece of arithmetic worth recording, because it is what lets me trust `progress()`: a tween from
`x:180` to `x:50` read back through `gsap.getProperty('#dot','x')` returned `115` at
`progress(0.5)` — exactly half way.

## ScrollTrigger

```js
ScrollTrigger.create({ trigger: '#section-2', start: 'top 80%', end: 'bottom 20%',
  toggleActions: 'play none none reverse' })

// scrubbed instead: progress follows the scrollbar
gsap.to('.parallax', { y: -120, ease: 'none',
  scrollTrigger: { trigger: '#section-2', start: 'top bottom', end: 'bottom top', scrub: true } })
```

Things that have bitten me:

- `markers: true` is a build-time aid. Left in, it ships debug dots to the page.
- `ScrollTrigger.refresh()` is needed after anything that changes layout height: fonts loading,
  images arriving, an accordion opening. A ScrollTrigger computed before a web font swaps is
  computed against the wrong geometry.
- `pin: true` inserts a spacer element, which can fight a `position: sticky` parent.

## React (the widget case)

Animations live in an effect and need cleaning up, or StrictMode's double-invoke fires them twice
and route changes leave orphans:

```jsx
useEffect(() => {
  const ctx = gsap.context(() => { gsap.from('.card', { y: 24, opacity: 0, stagger: 0.06 }) }, ref)
  return () => ctx.revert()          // ctx.revert() undoes the tweens AND the inline styles
}, [])
```

SplitText needs reverting as well — an already-split element cannot be split again:

```jsx
const st = new SplitText(el, { type: 'chars' })
// later: st.revert()
```

`useGSAP()` from `@gsap/react` is the packaged version of this. `gsap.context` on its own is fine
and pulls in no extra dependency.

## Reduced motion

A page that animates on scroll has to answer `prefers-reduced-motion`. GSAP's own helper expresses
both branches in one place, which is the tidiest version I have found:

```js
const mm = gsap.matchMedia()
mm.add({
  reduce: '(prefers-reduced-motion: reduce)',
  ok:     '(prefers-reduced-motion: no-preference)',
}, (ctx) => {
  const { reduce } = ctx.conditions
  if (reduce) gsap.set('.card', { clearProps: 'all' })      // land in the final state, no motion
  else        gsap.from('.card', { y: 24, opacity: 0, stagger: 0.06 })
})
```

`mm.revert()` on cleanup. Lenis honours the same setting by itself, so it needs no branch.

## Lenis and ScrollTrigger together

Smooth scroll and scroll triggers have to share one clock, or the triggers fire against a stale
position:

```js
const lenis = new Lenis({ autoRaf: true, anchors: true })
lenis.on('scroll', ScrollTrigger.update)
gsap.ticker.add((time) => lenis.raf(time * 1000))   // GSAP time is seconds, Lenis wants ms
gsap.ticker.lagSmoothing(0)                          // or scroll animations lag on a hitch
```

With `autoRaf: true` on Lenis, the `gsap.ticker.add` line comes out and one rAF owner is chosen —
running both integrates the scroll twice per frame. `anchors: true` is what keeps in-page anchor
links working.

## SVG plugins

| Plugin | Use | Note |
| --- | --- | --- |
| SplitText | chars/words/lines for typography | `revert()` before re-splitting |
| DrawSVGPlugin | line-drawing effect | `gsap.set(path, { drawSVG: '0% 50%' })`; needs a real `stroke` |
| MotionPathPlugin | move along a path | writes a transform — verified |
| MorphSVGPlugin | morph between paths | mismatched point counts need `shapeIndex: 'auto'` |

These are the ones with a robotics-shaped use. A trajectory, a tool path or a cable route is a path,
so `MotionPath`, or a scrubbed `DrawSVG`, can show it being traced — which is what
[`../demos/scroll-story/index.html`](../demos/scroll-story/index.html) does.

## Pitfalls

- **The static state has to be the final state.** A tween must not be the only thing that makes
  content visible. A bar chart whose bars were `transform: scaleX(0)` in CSS and revealed by
  `gsap.to(..., {scaleX: 1})` came out invisible under `prefers-reduced-motion`, because the tween is
  exactly what gets skipped. The fix is to write the finished look in CSS and animate **from** the
  hidden state with `gsap.from('.bar', { scaleX: 0 })`. That is also why `from` tweens are the safer
  direction for text and diagrams: if the script dies, the content is still on the page.
- **Clamp `dt` from below as well as above.** `Math.min(dt, 0.05)` still lets a clock that goes
  briefly backwards produce a negative step, and an exponential filter then integrates the wrong
  way. `Math.max(0, Math.min(dt, 0.05))` is the version that holds. This silently inverted a lag
  curve until the numbers were compared against the closed form.
- **Animate `transform` and `opacity`, not layout.** Animating `top`, `width` or `height` re-lays-out
  the page every frame. `x`, `y`, `scale`, `rotation` and `autoAlpha` are the cheap ones.
- **Kill what gets created.** `tl.kill()`, `ctx.revert()`,
  `ScrollTrigger.getAll().forEach(t => t.kill())`. Orphaned triggers keep firing after a section is
  gone.
- **Two smooth-scrollers at once** — Lenis plus GSAP's ScrollSmoother — is a bug rather than a
  feature. One.

### With Lenis on the page

- **`window.scrollTo()` stops working.** Lenis owns the scroll position and snaps back to its own
  state on the next frame, so a programmatic jump silently does nothing — and in a headless capture
  that looks like a blank page rather than a failed scroll. The working form is
  `lenis.scrollTo(y, {immediate: true})`, with the instance exposed as `window.__lenis = lenis` so
  navs, deep links and checks can reach it. This cost me an hour once.
- One rAF owner only: `autoRaf: true` on Lenis **or** `gsap.ticker.add(...)`.

## Verifying that it actually ran

Headless and text-first is what works for me:

```bash
CHROME="/c/Program Files/Google/Chrome/Application/chrome.exe"
"$CHROME" --headless=new --user-data-dir="$LOCALAPPDATA/Temp/gsap-check" \
  --virtual-time-budget=8000 --dump-dom "file:///C:/path/page.html" 2>&1 | grep -iE 'CONSOLE|id="report"'
```

Write a marker into the DOM from the page — a `#report` div is enough — and have it state
`gsap.version`, whether each plugin resolved **by constructing it**, one `gsap.getProperty()` read
back at a known timeline `progress()`, and one `getComputedStyle` of something a plugin touched
(DrawSVG's `strokeDasharray`). Numbers that match hand-computed values are the proof; a page that
looked animated once in one browser session is not.

Two habits that have paid off:

- **Cross-check one plugin against the maths it replaces.** Placing a dot with `MotionPathPlugin`
  *and* computing the same point with `path.getPointAtLength(progress * totalLength)` gives two
  independent answers, and when they agreed to `0.00px` the placement was proven. The same trick
  works for a drawn quantity: the error segment in the scroll-story demo read `288.73px`, and the
  chord formula `2R·sin(θ/2)` predicts `288.4px`.
- **A vision pass reads topology and layout reliably, and digits unreliably.** It caught a diagram
  drawn as a series compensator when the caption described a parallel feedforward structure — a real
  error — and separately misread `6.203`, `160.8` and `3.15.0` as other numbers. So I act on what it
  says about *structure* and grep the file for anything it says about *values*.

A ready-made instance of the whole verification loop is
[`../vendor/selftest.html`](../vendor/selftest.html), and a full worked page is
[`../demos/scroll-story/`](../demos/scroll-story/), with its own
[`README.md`](../demos/scroll-story/README.md) recording what was checked and the numbers it
produced.
