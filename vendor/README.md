# vendor/ — pinned front-end libraries, offline

Copies of the two libraries the demos load, so a single-file page can pull them in with a plain
`<script src>` and work from `file://` with no npm and no CDN.

**Fetched 2026-09-27. Check the versions before assuming these are current.**

## What is here

| Library | Version | Files | Licence |
| --- | --- | --- | --- |
| **GSAP** | **3.15.0** | `gsap/gsap.min.js` (73 KB) + 10 plugins | GSAP Standard Licence — free, including commercial use. **Not MIT.** |
| **Lenis** | **1.3.26** | `lenis/lenis.min.js` (18 KB) + `lenis.css` | MIT — `Copyright (c) 2024 darkroom.engineering` |

GSAP's licence is not an open-source licence, and the operative sentences are worth reading before
reusing these files anywhere else. They are quoted, with the file header and the one exclusion, in
[`gsap/LICENSE.md`](gsap/LICENSE.md). Lenis's `lenis.min.js` carries no notice of its
own — I grepped it for `licen`, `copyright` and `@license` and found nothing — so the verbatim MIT
text, fetched from the `v1.3.26` tag, is in [`lenis/LICENSE`](lenis/LICENSE).

### GSAP plugins included

`ScrollTrigger` · `ScrollToPlugin` · `SplitText` · `DrawSVGPlugin` · `MorphSVGPlugin` ·
`MotionPathPlugin` · `Flip` · `Draggable` · `InertiaPlugin` · `CustomEase`

Deliberately **not** included: `ScrollSmoother` (GSAP's own smooth-scroll — it fights Lenis, and
only one of the two can be driving the scroll), `Observer`, `TextPlugin`, `PixiPlugin`, the physics
plugins, `GSDevTools`, `MotionPathHelper` and the ease packs. Add one the same way if a project
needs it.

Plugin files have to match the core version, which is why they all sit in one folder at one release.
Mixing in a plugin from another GSAP release produces failures that look like bugs in the calling code.

## Loading it in a single-file page

Order matters: core, then plugins, then `registerPlugin`, then animate.

```html
<script src="../../vendor/gsap/gsap.min.js"></script>
<script src="../../vendor/gsap/ScrollTrigger.min.js"></script>
<script src="../../vendor/gsap/SplitText.min.js"></script>
<script src="../../vendor/gsap/DrawSVGPlugin.min.js"></script>
<script src="../../vendor/gsap/MotionPathPlugin.min.js"></script>
<link rel="stylesheet" href="../../vendor/lenis/lenis.css">
<script src="../../vendor/lenis/lenis.min.js"></script>
<script>
  gsap.registerPlugin(ScrollTrigger, SplitText, DrawSVGPlugin, MotionPathPlugin)
  new Lenis({ autoRaf: true, anchors: true })     // anchors: true, or anchor links stop working
</script>
```

The paths above are the ones the pages in `demos/` actually use. There is one copy of each library
and both demos reach it with a relative path up to this folder — copying two or three files into a
project folder is usually tidier than reaching across directories.

## Proof it works offline

`selftest.html` loads every file above from disk and reports what resolved. Run on 2026-11-06, from
outside a server, straight off the filesystem:

```
gsapVersion=3.15.0
registered=ScrollTrigger:ok,SplitText:MISSING,DrawSVGPlugin:ok,MotionPathPlugin:ok,CustomEase:ok
splitChars=24
splitReverted=yes
drawSVGdash=117.979px, 118.079px
motionPathTransform=matrix(1,0,0,1,180,0)
timelineMidX=115
lenisInstance=ok
lenisReducedMotion=false
done=1
```

`timelineMidX=115` is the one worth reading closely: a tween from 180 to 50, scrubbed to progress
0.5, gives exactly 115. That is the paused-timeline-and-scrub pattern, checked.

The command, with the path to whatever copy of the repository is in front of you:

```bash
chrome --headless=new --virtual-time-budget=8000 --dump-dom \
  "file:///<path-to-repo>/vendor/selftest.html"
```

On Windows, `chrome` is usually
`"/c/Program Files/Google/Chrome/Application/chrome.exe"` when run from a bash shell.

**One trap this test surfaced:** `SplitText:MISSING` in `gsap.core.globals()` is a **false
negative**. SplitText is a rewritten class in 3.13+ and does not list itself there, but it works —
`splitChars=24` above is the proof. Verify SplitText by constructing one, not by introspecting
globals.

## Updating

```bash
curl -sS https://registry.npmjs.org/gsap/latest | python -c "import sys,json;print(json.load(sys.stdin)['version'])"
```

Then re-fetch from `https://unpkg.com/gsap@<version>/dist/<file>`, re-run `selftest.html`, and
re-read `https://gsap.com/standard-license` — GreenSock can revise it, and the header year above is
2026.
