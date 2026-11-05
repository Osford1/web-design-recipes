# scroll-story — a scroll-driven SVG explainer

A worked example of the vendored toolkit doing the thing it was adopted for: a diagram that draws
itself, a trajectory that follows a path through a lag, and a result with a number in it — all driven
by scroll position.

Open `index.html`. No server, no build, no CDN. The libraries come from the repository's single
vendored copy at [`../../vendor/`](../../vendor/), two levels up, so there is one version number in
the repository rather than one per demo.

## Files

| Path | What |
| --- | --- |
| `index.html` | the page — all of the code |
| `img/shot_fullpage.png` | the whole page in one frame, reduced-motion state |
| `img/shot_hero.png` | the opening frame at load |
| [`../../vendor/gsap/`](../../vendor/gsap/) | GSAP 3.15.0 core + ScrollTrigger, SplitText, DrawSVGPlugin, MotionPathPlugin |
| [`../../vendor/lenis/`](../../vendor/lenis/) | Lenis 1.3.26 + its stylesheet |

Licences: [`../../vendor/gsap/LICENSE.md`](../../vendor/gsap/LICENSE.md),
[`../../vendor/lenis/LICENSE`](../../vendor/lenis/LICENSE), summarised in
[`../../CREDITS.md`](../../CREDITS.md). GSAP is under GreenSock's standard "no charge" licence rather
than an open-source one, which is worth knowing if `vendor/` is reused in another project.

## What each piece does

| Piece | Where | Note |
| --- | --- | --- |
| `DrawSVGPlugin` | section 1 | the amber feedforward branch draws first, then the feedback loop |
| `MotionPathPlugin` | section 2 | carries the reference dot around the dashed circle (`M600,230 A150,150 …`) |
| `getPointAtLength` | section 2 | places the lagging actual dot — a plugin is not needed for an arbitrary position |
| lag filter | section 2 | `1 − exp(−dt/τ)`, τ = 0.22 s, the same first-order lag my simulated plant uses |
| `SplitText` | hero | chars, staggered in on load |
| `ScrollTrigger` | everywhere | `scrub` ties each scene's progress to scroll position |
| `Lenis` | the page | smooth scroll, with `ScrollTrigger.update` on its scroll event |

## Verification

The page carries its own seam, so a check does not need a browser session:

- `window.__report()` → one line: versions, ScrollTrigger count, SplitText elements, the DrawSVG dash
  values, `p` against `lagged`, whether MotionPath's placement agrees with the path maths, and the
  drawn error gap.
- `window.__state()`, `window.__step(n, dt)` → advance the lag filter by n frames. Headless Chrome's
  virtual time starves `requestAnimationFrame`, so the frame loop may not tick; this calls the same
  maths directly. This is the seam that made the table below possible.
- `window.__lenis` → the Lenis instance. **`window.scrollTo()` does not work on this page**: Lenis
  owns the scroll and snaps back to its own state on the next frame. Use
  `window.__lenis.scrollTo(y, { immediate: true })`.

Run against this repository in headless Chrome (`--headless=new --dump-dom`, 9000 ms virtual-time
budget), the seam reports:

```
at load    gsap=3.15.0 | stCount=5 | splitChars=23 | drawSVG=65.0247px, 41.0753px | scrollY=0 | p=0.0000 lagged=0.0000 | motionPathVsMath=0.00px | errLine=0.00px | lenis=ok
at #s2     scrollY=793 | p=0.4457 lagged=0.1166 | motionPathDotAt=308.6,280.3 mathAt=308.6,280.2 | motionPathVsMath=0.03px | errLine=257.82px
reduced    stCount=1 | splitChars=0 | drawSVG=none | p=1.0000 lagged=0.8200 | motionPathVsMath=0.00px | errLine=160.77px | bar=matrix(1, 0, 0, 1, 0, 0)
```

Then two closed-form checks. These are the point of the exercise: the drawing has to agree with the
mathematics, or the picture is decoration.

**The lag filter.** At one 1/60 s step from `p = 0.4254` the page reports `lagged/p = 0.0729`. The
closed form, `1 − exp(−(1/60)/0.22)`, is `0.0730`. That is the whole filter, and it is the same
first-order lag my simulated plant uses — which is why the amber dot's behaviour is a fair picture of
the controller's.

**The error gap.** The dashed circle is `M600,230 A150,150 0 1,1 300,230 …`, so R = 150 px, and the
chord between two positions `Δ` of a turn apart is `2R·sin(Δπ) = 300·sin(Δπ)`. `lagged` depends on how
many frames have elapsed before the line is written, so the check is that `errLine` equals the chord of
the difference the same line reports:

| where | `p` | `lagged` | Δ | page `errLine` | chord `300·sin(Δπ)` | difference |
| --- | --- | --- | --- | --- | --- | --- |
| at `#s2` | 0.4457 | 0.1166 | 0.3291 | 257.82 px | 257.79 px | 0.03 px |
| reduced motion | 1.0000 | 0.8200 | 0.1800 | 160.77 px | 160.75 px | 0.02 px |

The drawn gap matches the closed-form chord to a few hundredths of a pixel, so the number beside the
picture is the geometry of the picture. The same line puts `MotionPathPlugin`'s dot and
`getPointAtLength(progress × totalLength)` 0.03 px apart at `#s2`, and 0.00 px apart at load and under
reduced motion — the two agree, which is the only reason the dot is worth drawing twice.

## The numbers in section 3

The three rows — feedback only `6.203 mrad`, viscous model feedforward `6.160 mrad`, learned
feedforward `1.131 mrad` — are **output from a simulation I wrote**: a single-axis servo model with
friction and presliding hysteresis, 4 s at 1 kHz. They are not bench measurements from a physical rig,
and the ratio between the first and third (5.48, shown on the page as 5.5×) is a ratio between two
simulated runs under the same feedback gains.

That distinction is the reason this page has a footnote at all. A number from a simulation is a real
number, and it answers a real question about the controller; it is not evidence about hardware.

## Reduced motion

With `prefers-reduced-motion: reduce` nothing animates: no tweens are built, `SplitText` is not
applied, the diagram is drawn statically, the bars are at full width, and the trajectory lands at a
representative mid-lap lag (`REDUCED_LAG = 0.82`) so the gap — the thing section 3 exists to show —
is still on the page rather than converged away. The probe confirms it: `stCount=1`, `splitChars=0`,
`drawSVG=none`, every bar at `matrix(1, 0, 0, 1, 0, 0)`, and the gap reading 160.77 px.

The static state is the final state; animation is an enhancement on top. That lesson was learned here
and it cost a working chart: the bars were originally made visible only by their own tween, so with
motion disabled they vanished. The same rule is why `.reveal` cards in the other demo are visible in
CSS and only hidden once a script has decided motion is allowed.

## Capturing it

Full page in one frame, reduced motion, section padding tightened so it fits a single viewport:

```bash
chrome --headless=new --force-prefers-reduced-motion \
  --window-size=1440,2050 --force-device-scale-factor=1.5 \
  --virtual-time-budget=16000 --screenshot="C:/path/shot.png" "file:///C:/path/index.html"
```

**Known limitation:** a capture taken *after a programmatic scroll* comes out black in headless
Chrome — the newly exposed area is not rasterised under virtual time. That is an artifact of the
capture rather than of the page: the DOM state, the geometry and the readouts all verify correctly, as
the table above shows. For a scrolled frame, a real browser session is the way to get it, or capture
the whole page in one tall viewport as above.
