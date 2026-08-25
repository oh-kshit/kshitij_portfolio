# Project Log — AI Creative Portfolio

> **For Claude: read this file first in every new thread.** Single source of truth
> for project state. Update it at the end of every session.

## Current state

- **What this is now:** a single-page AI creative portfolio — scroll-scrubbed
  hero film + a Pinterest-style board of everything made with AI.
- **Live?** No. Not deployed anywhere yet. No URL, no domain.
- **Pieces on the board:** 2 of 7 advertised categories filled.
- **20-day challenge:** 1/20 shipped (Day 1, Jul 5). Paused — the portfolio
  itself became the work.
- **Last session:** Aug 17, 2026 — hero rebuilt as a frame sequence, board
  layout and interaction rebuilt, folder cleaned.

## ⚠️ How to preview — this has broken things twice

**Do not double-click `index.html`.** Opening as `file://` blocks the browser
from loading the frame sequence — the hero comes up black with a broken-image
icon. Nothing is wrong with the site when this happens.

**Do not use `python3 -m http.server`.** It doesn't implement HTTP Range
requests, so any video seeking silently fails on it.

Use this:

```
cd "$HOME/Desktop/20 days of AI/20 days of posting" && npx --yes serve -l 8000
```

→ **http://localhost:8000**. Netlify/Vercel/GitHub Pages all serve correctly, so
production is fine. `diagnose.html` in this folder reports what's wrong if the
hero ever looks broken again.

## The hero — how it works

Your film as **278 JPEG frames** (`ezgif-508b692ec4cdf7b9-jpg/`, 1920×1080, 18MB),
scrubbed on a `<canvas>` by scroll position. 750vh track, full-bleed.

**Why frames and not video:** `video.currentTime = x` is an async *seek* — a
request to decode an arbitrary frame. Every scroll frame fires one, the decoder
can't service them, the browser drops them. That's the operation, not the file,
so no amount of re-encoding fixes it. Drawing an already-decoded image is a copy.
There is no seek anywhere in the hero now.

**The one thing that must not be removed:** `img.decode()` is called on load, so a
frame is only marked ready once decoded. Letting `drawImage` trigger decode lazily
put a full JPEG decode *inside the scroll path* — measured 111ms median frame
time. With eager decode: 24.2ms, against a 27ms floor for the test machine with
no images at all. It's commented in the file.

Frames load coarse-to-fine (every 16th → 8th → 4th → 2nd → all), so scrubbing
works almost immediately and refines silently. If a frame isn't ready it draws the
nearest one that is.

Tiers set before first paint via `data-hero`: `full` = all 278 · `lite`
(≤900px / saveData / 2g) = every 4th frame, 400vh · `still` (reduced-motion) =
frame 1 only.

## Key files

| File | Purpose | Rule |
|---|---|---|
| `index.html` | The whole site | Everything lives here — one file |
| `ezgif-508b692ec4cdf7b9-jpg/` | 278 hero frames | The hero's actual source. Don't rename. |
| `assets/hero-graded.mp4` | Original film master, 33MB | Only used by the board lightbox — see DEPLOY.md |
| `day-01/index.html` | Day 1 like button | Linked live from the board |
| `diagnose.html` | Preview troubleshooter | Double-click if the hero looks broken |
| `DEPLOY.md` | How to preview + ship | — |
| `LOG.md` | This file | Update every session |
| `20-day-challenge-plan.md` | The 20 challenges | Iterate on challenges HERE, not in chat |
| `PORTFOLIO-PROCESS.md` | **Superseded.** Describes a chrome/void scroll-story direction that was not built. Keep for ideas only. |

## Shipped

| Day | Date | What | Posted? |
|---|---|---|---|
| 01 | Jul 5 | Like button v4 — combos + hold-to-charge, hidden Customize dock, Export → standalone ~5KB widget with config baked in | ☐ X ☐ LI ☐ IG |

## Decisions made

- Single self-contained `index.html`. No build step, no framework.
- Dark aesthetic (#161616 bg, #2b4bf2 accent), Instrument Serif + Inter.
- Hero = scroll-scrubbed frame sequence. Not video. See above.
- Board = real DOM columns, each piece appended to the shortest column so
  **order is preserved** as you read down. CSS `column-count` was wrong: it fills
  column 1 top-to-bottom first, so piece 12 lands bottom-right.
- Board tiles are `<button>`s — keyboard reachable, focus ring, screen-reader
  labelled. Titles and badges always visible on touch (hover-only made them
  permanently invisible on phones).
- Live HTML pieces mount their iframe only within 400px of the viewport and
  unmount when scrolled away.
- **No derived/duplicate media in the repo.** One master per asset.

## Open

- **Not deployed.** Everything else is downstream of this.
- 5 of 7 board categories are empty and render "coming soon" dead ends. Cheapest
  fix: hide zero-count chips in `buildRail()` so it self-heals.
- Adding a piece means hand-editing the `WORK` array in `index.html`.
- Categories are by media type (images/videos/gifs) rather than by kind of work —
  worth deciding which this portfolio is actually organised around.
- Two known cosmetic bugs, deliberately left alone: nav links overlap the
  Manual↔AI toggle, and the filter chips collide with the nav on scroll. One line
  each.
- The Framer side has no toggle back, so Manual↔AI is a one-way trip.
- `_DELETE-ME/` — 18MB of superseded files. Drag to trash.
- `index-BEFORE-hero-fix.html` — pristine pre-Aug-17 original. Delete once the
  current build is confirmed good.

## Session protocol

1. New thread per work session.
2. First message: "Read LOG.md".
3. Preview with `npx serve`, never by double-clicking.
4. End of session: update this log before wrapping up.
