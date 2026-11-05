# GSAP licence notes

**Files here:** `gsap.min.js` plus ten plugins, all at version **3.15.0**.
**Licence:** GreenSock's standard "no charge" GSAP licence. Free to use, **including commercial
use**. This is *not* an open-source licence and is not MIT — do not describe it as one.
**Licence text:** <https://gsap.com/standard-license> (canonical, and it can be revised).
**Read on:** 2026-11-06.

The licence text is not reproduced in full here because GreenSock can revise it and the canonical
copy is one click away. What follows is the header each file already carries, quoted verbatim, and
the sentences from the licence page that decide what this repository may do.

## What each file says about itself, verbatim

Every one of the eleven files opens with this block. The only differences between them are the name
on line 2 (`GSAP`, `ScrollTrigger`, `SplitText`, …) and `SplitText`'s, which puts the last two lines
together on one line:

```
/*!
 * GSAP 3.15.0
 * https://gsap.com
 * 
 * @license Copyright 2026, GreenSock. All rights reserved.
 * Subject to the terms at https://gsap.com/standard-license.
 * @author: Jack Doyle, jack@greensock.com
 */
```

The per-file names and versions, as read from those headers:

| File | Name in header | Version |
| --- | --- | --- |
| `gsap.min.js` | GSAP | 3.15.0 |
| `ScrollTrigger.min.js` | ScrollTrigger | 3.15.0 |
| `ScrollToPlugin.min.js` | ScrollToPlugin | 3.15.0 |
| `SplitText.min.js` | SplitText | 3.15.0 |
| `DrawSVGPlugin.min.js` | DrawSVGPlugin | 3.15.0 |
| `MorphSVGPlugin.min.js` | MorphSVGPlugin | 3.15.0 |
| `MotionPathPlugin.min.js` | MotionPathPlugin | 3.15.0 |
| `Flip.min.js` | Flip | 3.15.0 |
| `Draggable.min.js` | Draggable | 3.15.0 |
| `InertiaPlugin.min.js` | InertiaPlugin | 3.15.0 |
| `CustomEase.min.js` | CustomEase | 3.15.0 |

`gsap.min.js` also reports `3.15.0` at runtime — `gsap.version` is what `vendor/selftest.html`
prints.

## The sentences that matter

Quoted from <https://gsap.com/standard-license>, read 2026-11-06. The page states its effective
date as April 30, 2025, last modified May 30, 2025, `Copyright (©) 2025, Webflow`.

On cost, from the plain-English summary:

> You may use the code at no charge in commercial or non-commercial apps, web sites, games,
> components, and other software as long as end users are not charged a fee of any kind to use your
> product or gain access to any part of it.

The single exclusion, from the definitions:

> "Prohibited Uses" means any implementation and/or use of GSAP Products in tools that allow users
> to build visual animations without code that encourages, induces, or materially assists in
> creating a solution that competes with Webflow's visual animation building capabilities.

And from the restrictions:

> You may not: … Remove or alter any proprietary notices or branding from GSAP Products.

## What that means for this repository

- The demos that load these files are not a visual animation builder, so they are not a Prohibited
  Use. Neither is publishing them.
- Nothing in this repository makes the end user pay to use it, so the "no charge" condition holds.
- The `/*! … */` headers are left byte-for-byte intact in every file, as the restriction above
  requires. Stripping them would breach the licence.
- If this repository ever grew a visual tool that let someone assemble GSAP animations without
  writing code, this licence would stop covering that use.
- GreenSock may revise the licence. A pinned 3.15.0 is the version I read; if a later GSAP release
  is vendored here, re-read the page first.

## What I would do differently

Vendoring was a deliberate choice so `demos/` keeps working from `file://` with no network. The
alternative — a fetch script that pulls the pinned files at build time — would keep the repository
smaller and make the dependency obvious, at the cost of a network requirement on first run. Both
were on the table; the offline requirement won. A fetch script is the version I would try if the
pinned set ever grows past what a reader can see at a glance.

I am not a lawyer, and this file is a record of what I read rather than legal advice.
