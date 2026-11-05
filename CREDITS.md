# Credits and licences

Everything in this repository that I did not write is listed here with its licence. Nothing is
vendored silently.

## The article

**"14 Stunning HTML Websites"** by **Colin Newcomer**, published on the HubSpot blog, updated
05/14/25 — <https://blog.hubspot.com/website/html-websites>.

The selection of fourteen sites is the article's. Every per-site note in `docs/teardown.md` starts
from its commentary; the colour, type-size and radius counts are mine. The five-point summary of
what the article teaches, at the top of that file, is my paraphrase of its argument, not its text.
The fragments I quote directly are in quotation marks, including `"technically complex"`.

The article is all rights reserved and is not redistributed here — only cited and briefly quoted.

## The fourteen sites

The colours, font sizes, radii and library detections in this repository were **measured** by
fetching these pages and parsing their CSS. The measurements are facts about publicly served
stylesheets and are published with attribution to the site they came from.

| # | Site | URL |
| --- | --- | --- |
| 1 | Packabo | packabo.com |
| 2 | Joshua's World ⚠ unverified | joshuas.world |
| 3 | Ruby on Rails | rubyonrails.org |
| 4 | Understanding Neurodiversity | projectlima.co/neurodiversity |
| 5 | IVS.tv | ivs.tv |
| 6 | Caffeine Post ⚠ unverified | caffeinepost.com |
| 7 | Dumpling Delivery (Mailchimp) | dumplingdelivery.mailchimp.com |
| 8 | Adidas "Make Your Move" ⚠ unverified | herzo.adidas-group.com |
| 9 | Ayako Taniguchi | ayakotaniguchi.jp |
| 10 | Earth Eclipsed | eartheclipsed.com |
| 11 | Pencilvania | pencilvania.stutpak.com |
| 12 | Sosai Mas Oyama | mas-oyama.com |
| 13 | DD.NYC | dd.nyc |
| 14 | La Guía de Cirugía Cardíaca | guiacirugiacardiaca.com |

⚠ Three sites could not be fetched from my network (TLS handshake failure). For those three there
is no measurement at all — the notes are the article's commentary, and they stay marked unverified
everywhere they appear.

**No markup, stylesheet, image, font file or logo from any of these sites is copied into this
repository.** The repository describes them and links them; it displays none of their assets.

## Vendored libraries

These ship in `vendor/` so the demos work offline from `file://`.

### GSAP 3.15.0 — core plus ten plugins

- **Licence:** GreenSock's standard "no charge" GSAP licence. Free to use, including commercial
  use; **not an open-source licence** and not MIT.
- **Version pinned:** 3.15.0 (core and every plugin from the same release).
- **Files:** `gsap.min.js`, `ScrollTrigger.min.js`, `ScrollToPlugin.min.js`, `SplitText.min.js`,
  `DrawSVGPlugin.min.js`, `MorphSVGPlugin.min.js`, `MotionPathPlugin.min.js`, `Flip.min.js`,
  `Draggable.min.js`, `InertiaPlugin.min.js`, `CustomEase.min.js`.
- **Licence text:** <https://gsap.com/standard-license>. The operative sentences I read, and the
  licence header quoted verbatim from each file, are in `vendor/gsap/LICENSE.md`.
- **The one exclusion:** the licence forbids using GSAP in tools that let users build visual
  animations without code where that competes with Webflow's visual animation builder. Nothing in
  this repository is such a tool.
- Every file's `/*! ... */` copyright header is preserved byte-for-byte. Removing or altering it
  would breach the licence.

### Lenis 1.3.26

- **Licence:** MIT.
- **Copyright:** `Copyright (c) 2024 darkroom.engineering`.
- **Files:** `lenis.min.js`, `lenis.css`.
- **Licence text:** the verbatim MIT text is in `vendor/lenis/LICENSE`. The minified file itself
  ships no copyright or licence string — I grepped it for `licen`, `copyright` and `@license` and
  found nothing — so that file is what carries the notice.
- Source: <https://github.com/darkroomengineering/lenis>, tag `v1.3.26`.

## Named but not shipped

These are discussed by name in the notes. No code of theirs is vendored here.

| Project | Licence | Where it is discussed |
| --- | --- | --- |
| **three.js** | MIT — `Copyright © 2010-2026 three.js authors`, <https://github.com/mrdoob/three.js> | `docs/toolkit-choices.md` (rung 5 of the ladder). I hold a pinned copy of an old build for other projects; it is not published here, and nothing in this repository loads it. |
| **Vanta.js** | MIT — `Copyright 2020 Teng Bao`, <https://github.com/tengbao/vanta> | `docs/toolkit-choices.md`. Evaluated and rejected: its setup pins an old three.js with a UMD global build, which would mean shipping a second, ancient copy of three.js. |
| **React Bits** | open source, <https://reactbits.dev> | `docs/toolkit-choices.md`. Explicitly a source to copy from, not a dependency, so nothing is vendored. |
| **GSAP `ScrollSmoother`** | same GSAP licence as above | `vendor/README.md`, `docs/toolkit-choices.md`. Deliberately not vendored — it is GSAP's own smooth scroller and it conflicts with Lenis. |

## Fonts named in the notes

Calibre, IBM Plex Mono, Barlow Semi Condensed, Manrope, Open Sans, Pano and Autoscape are named in
the notes as observations from those sites' CSS. **No font file is bundled anywhere in this
repository.** If IBM Plex Mono is ever bundled with `demos/motion-lab/`, it must come from its own
OFL-licensed release with its `OFL.txt`. That decision is still open.

## My own notes

The write-ups in `docs/` are my own working notes, published here as prose. `docs/recipes.md` is
the public form of the page-building checklist I keep for myself, and `docs/gsap-notes.md` is that
checklist's GSAP reference. Nothing in them is derived from anyone else's material.

## Licence for what I wrote

MIT — see `LICENSE`. That covers the notes, `boilerplate/starter.html`, both demo pages,
`vendor/selftest.html`, `vendor/README.md` and this file. It does not cover anything under
`vendor/gsap/` or `vendor/lenis/`.
