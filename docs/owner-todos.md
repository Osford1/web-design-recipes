# Owner todos

Things that need me — a decision, an account, hardware, or a network I do not have — rather than more
writing. Anything here is also flagged in place with an `<!-- TODO(owner): ... -->` comment where it
bites. Ordered by what would improve the repository most.

| # | What is needed | Why it is open | Where |
| --- | --- | --- | --- |
| 1 | Re-fetch `joshuas.world`, `caffeinepost.com` and `herzo.adidas-group.com` and measure them, then drop the ⚠ markers | All three failed with a TLS handshake error on my network on 2026-08-30, so three of the fourteen entries are the article's commentary rather than my measurement. Needs a different network or a proxy. | `README.md`, `docs/teardown.md`, `CREDITS.md` |
| 2 | Run both demos in Firefox and Safari and record the result | Both are verified in Chrome only. Safari is the one that matters: it caps Lenis at 60fps and its `prefers-reduced-motion` handling differs. | `demos/README.md` |
| 3 | A keyboard and screen-reader pass over both demos | Neither has had one. The demos are the part of this repo that other people would actually run, and the state buttons and the Easter egg are the likely problems. | `demos/*/index.html` |
| 4 | Capture a scrolled frame of `scroll-story` from a real browser session | The two screenshots are reduced-motion, whole-page captures. A capture taken after a programmatic scroll comes out black in headless Chrome — the newly exposed area is not rasterised under virtual time. | `demos/scroll-story/img/` |
| 5 | Check whether GSAP has shipped past 3.15.0, and if so re-vendor core and all ten plugins in one pass | Plugin and core versions have to match; a mixed set produces failures that look like bugs in the calling code. One release at a time. | `vendor/gsap/`, `vendor/README.md` |
| 6 | Decide whether the `vendor/` updates become a script | A fetch-and-verify script would make item 5 a command instead of a procedure. The version pinning and the plugin pairing are the parts a script would have to respect. | `vendor/gsap/LICENSE.md` |

Nothing in this file blocks the repository working as it stands. It is a list of the known gaps, kept
so that "still learning" is specific rather than a disclaimer.
