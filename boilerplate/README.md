# The boilerplate

[`starter.html`](starter.html) is the page I start a build from. Double-click it — it is one file
with no dependencies, and it renders its own token swatches and layout demo so the scaffolding is
visible rather than implied.

It is new code written from the notes in [`../docs/teardown.md`](../docs/teardown.md). Nothing in it
is lifted from any of the fourteen sites; what came from them is the handful of measured values
marked `measured` in the `:root` block, with the site each came from. The rest of the choices are
mine, and I am a beginner at this, so they are a starting point rather than a standard.

## The five rules, and what each one cost me

### 1. Border-box on everything

```css
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
```

Without it, a `width: 100%` element with padding and a border is wider than its parent, and every
layout that adds a border later shifts. I spent an unreasonable amount of time on a two-column block
that was one 1px border away from fitting, before I understood that `width` was measuring the content
box. This line is the cheapest fix in web development.

### 2. A `:root` token header

Palette, type scale, spacing, radii and motion all live as custom properties in one place. Ruby on
Rails carries its whole design on colour and type with no motion budget at all, and the reason its
system reads as a system is that the values are consistent rather than individually reasonable.

The part that changed how I work: changing one token changes the whole page. Before the token
header, every adjustment was a search for the other places the same number appeared.

### 3. Flex and grid for every alignment

Nothing in the starter is positioned by eye — no magic `margin-top`, no `position: absolute` standing
in for spacing. Alignment comes from `display: flex` or `display: grid` and their properties, so the
layout survives real content of the wrong length.

This one is a consequence of the teardown rather than a preference: the sites I measured that hold up
the best at any window size are the ones where the layout mode is doing the work.

### 4. An explicit `line-height` on the body

```css
body { line-height: 1.6; }
```

The one rule here that came from writing rather than from reading. Chinese and Latin text have
different baselines and x-heights, and with the browser default the paragraphs mix badly — one line
of Latin sits low, one line of Chinese sits high, and a page with both drifts as it scrolls.

1.6 is a visual judgement from a handful of pages, not a measurement. It is written here as a
provisional value, marked as one, so that I remember it can move.

### 5. One file

The starter has inline CSS and inline JavaScript and no imports. A single HTML file that opens by
double-click is a deliverable; a project that needs `npm install` before it renders is a project. The
demos need GSAP and Lenis, so they reach for [`../vendor/`](../vendor/) with plain `<script src>`
tags — still no build step, still working from `file://`. The reasoning is in
[`../vendor/README.md`](../vendor/README.md).

## The reduced-motion block

The starter carries the lesson that cost me the most. The `.reveal` rule is written as the
**finished** state:

```css
.reveal { opacity: 1; transform: none; }
html.motion .reveal { opacity: 0; transform: translateY(24px); /* ... */ }
```

The class `motion` is added by the script, and only when `prefers-reduced-motion` is not set. So with
no JavaScript, or with motion turned off, the content is present in the markup. The first version of this
had it the other way around — bars at `transform: scaleX(0)` in CSS, revealed by a tween — and under
reduced motion the chart was invisible, because the tween is exactly what gets skipped.

The `@media (prefers-reduced-motion: reduce)` block at the end of the stylesheet is the only place
motion is granted. It degrades to the static state rather than to nothing.

## What I would change about it

- The `--dur` variable collapses to `0.001ms` under reduced motion rather than being removed. That
  works, and reading it back later it is slightly sneaky; a tidier version would branch further up.
- The token set has no dark variant. Swapping one attribute instead of a palette would be the
  single-variable idea from Earth Eclipsed, applied to a whole page.
- The type scale is eight arbitrary steps taken from a measured scale rather than generated from the
  1.3 ratio. Generating it from `--size-body` and `--ratio` would make the relationship explicit.
