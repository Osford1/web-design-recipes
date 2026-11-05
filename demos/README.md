# The demos

Two single-file pages, each one a runnable version of the recipes in
[`../docs/recipes.md`](../docs/recipes.md). Double-click either one — `file://` is enough. No server,
no `npm install`, no CDN, no network. The two libraries both pages can reach sit pinned in
[`../vendor/`](../vendor/), loaded with plain `<script src>` tags.

| Demo | What it proves | Libraries |
| --- | --- | --- |
| [`motion-lab/index.html`](motion-lab/index.html) | tokens, a single-variable state machine, a cursor lerp, library-free scroll reveals, one Easter egg | none |
| [`scroll-story/index.html`](scroll-story/index.html) | DrawSVG, MotionPath, SplitText, ScrollTrigger scrub, Lenis smooth scroll | GSAP 3.15.0 + Lenis 1.3.26 |

`motion-lab` deliberately loads nothing. It is what the five rungs above GSAP can do, and it is the
page I would show someone who asked whether a library was needed.

## motion-lab

Four recipes in one page, each from a measured site:

- **The token header and the state machine** are Earth Eclipsed's pattern. One CSS variable,
  `--planet-size`, is flipped by `data-state` on `.planet-stage` — `idle` 22vh, `tracking` 34vh,
  `locked` 44vh — and a 2s transition does the rest. The three buttons and the orb both write the
  same attribute.
- **The cursor lerp** is the DD.NYC recipe: a dot that tracks the pointer exactly and a ring that
  trails it at 0.12 per frame, expanding over anything hoverable.
- **The scroll reveals** are the Guía Cardíaca recipe with no library at all — an
  `IntersectionObserver` adding a class, plus a CSS transition.
- **One Easter egg**, which is the DD.NYC recipe too: a plain heart button that flips the page to a
  light "day" palette and swaps ♡ for ♥. One per page, and it is a real button rather than a hidden
  gesture.

Two honest notes. The page asks for `IBM Plex Mono` and bundles no font file, so the hero renders in
whatever system mono is present — Cascadia Mono or Consolas on this machine, not that typeface.
And the card copy is filler from my own robotics notes, not design writing.

## scroll-story

The worked example: a block diagram of a parallel feedforward controller that draws itself with
`DrawSVGPlugin`, a reference dot carried around a path by `MotionPathPlugin`, `SplitText` on the
hero, `ScrollTrigger` with `scrub` on every scene, and `Lenis` for smooth scroll. It is the only demo
that needs the vendored libraries, and it is the one with a written note of its own:
[`scroll-story/README.md`](scroll-story/README.md).

Its section 3 numbers — an RMS tracking error of 6.203 and 6.160 mrad for two controllers, 1.131 mrad
for the third, and the 5.5× ratio between them — are **output from a simulation I wrote**: a
single-axis servo model with friction and presliding hysteresis, 4s at 1kHz. They are not bench
measurements from a physical rig, and the page says so in the section itself rather than only here.

## How each one was checked

A page that looks animated in one browser session is not evidence, so both were checked by reading
state out of the DOM in headless Chrome with a fixed virtual-time budget:

```bash
REPO="/c/path/to/web-design-recipes"
CHROME="/c/Program Files/Google/Chrome/Application/chrome.exe"
"$CHROME" --headless=new --user-data-dir="/c/Users/<user>/AppData/Local/Temp/wdr-check" \
  --virtual-time-budget=9000 --dump-dom \
  "file://$REPO/demos/scroll-story/index.html#s2" \
  2>/dev/null | grep -o 'gsap=[^<]*' | head -1
```

**scroll-story** carries its own seam, which is the stronger arrangement: a hidden `#report` div that
the page writes into 900ms after load, plus `window.__report()`, `window.__state()`,
`window.__step(n)` and `window.__lenis` for anything that needs to reach in. Loaded at the top of the
page it reports:

```
gsap=3.15.0 | stCount=5 | splitChars=23 | drawSVG=65.0247px, 41.0753px | scrollY=0 | p=0.0000 lagged=0.0000 | motionPathDotAt=600.0,230.0 mathAt=600.0,230.0 | motionPathVsMath=0.00px | errLine=0.00px | readoutGap=gap 0.0 px apart | bar=matrix(0, 0, 0, 1, 0, 0) | reducedMotion=false | lenis=ok
```

Loaded at `#s2` — mid-scroll, with `Lenis` having carried the page there — the same line reads
`scrollY=793 | p=0.4457 lagged=0.1166 | motionPathDotAt=308.6,280.3 mathAt=308.6,280.2 |
motionPathVsMath=0.03px | errLine=257.82px | readoutGap=gap 257.8 px apart`, with the wires drawn to
`106px, 0.1px`. The `lagged` value drifts a little between runs, because it depends on how many frames
elapsed before the line was written; `p`, the MotionPath comparison and `errLine` do not. The error gap
is a number the page computes, not a placeholder.

With `--force-prefers-reduced-motion` it reads `stCount=1 | splitChars=0 | drawSVG=none |
p=1.0000 lagged=0.8200 | errLine=160.77px | bar=matrix(1, 0, 0, 1, 0, 0) | reducedMotion=true`: no
ScrollTrigger scenes, no split text, no `DrawSVG` tween, every bar already at its final width, and
the lag held deliberately at 0.82 so the gap the section exists to show is still on the page. Neither
run logs a page error; the only stderr lines are Chrome's own extension-registry warnings.

**motion-lab** has no seam of its own, which is a gap rather than a feature. It was checked by
dumping the DOM and reading what came back: no page errors, one inline `<script>` and no external
ones, `#stage` starting at `data-state="tracking"`, 3 state buttons, 3 `.card` elements, 11
`.reveal` elements, the reduced-motion rule present in the stylesheet, and the Easter-egg button
present. The interactive claims needed a second pass, so the file was copied to a scratch directory
with a short click harness appended and run again:

```
before=tracking | after=locked | activeBtns=idle,tracking,locked* | day=true | eggGlyph=♥
```

Clicking the orb moves the one attribute and the button highlight follows it; clicking the heart
flips the palette and the glyph.

That harness also reported `revealVisible=0`, and it is staying in the notes rather than being
quietly dropped: at scroll position 0 in a dump-the-DOM probe the observer callbacks for the
below-fold cards had not fired, so that particular probe is no evidence either way about the reveals.
Watching them by eye in a real browser is the test that would count, and that test has not been
scripted.

One number in the scroll-story report is worth more than the rest, because it checks a library
against the maths it replaces: at `#s2` the report prints both `motionPathDotAt=308.6,280.3` (where
`MotionPathPlugin` put the reference dot) and `mathAt=308.6,280.2` (where
`path.getPointAtLength(progress × totalLength)` puts it), and they disagree by `0.03px`. The rest of
the detail is in [`scroll-story/README.md`](scroll-story/README.md) and
[`../docs/gsap-notes.md`](../docs/gsap-notes.md).

## What is not here

Neither demo is tested outside Chrome on Windows — Firefox and Safari are open items, and Safari's
60fps cap on Lenis is a documented limit rather than something I have reproduced. Neither demo has
had a keyboard or screen-reader pass. The screenshots in `scroll-story/img/` are of my own pages
only; nothing captured from the fourteen sites appears anywhere in this repository.
