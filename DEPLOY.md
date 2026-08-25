# Preview & deploy

## 1. How to preview — read this, it has cost real time twice

**Never double-click `index.html`.** That opens it as `file://`, where the
browser refuses to load the hero's frame sequence. You get a black hero with a
small broken-image icon in the corner. The site is fine; the preview method isn't.

**Never use `python3 -m http.server`.** It doesn't implement HTTP Range requests,
so any video seeking silently fails on it.

Use a real static server:

```
cd "$HOME/Desktop/20 days of AI/20 days of posting" && npx --yes serve -l 8000
```

Then open **http://localhost:8000**. Ctrl+C to stop.

Netlify, Vercel and GitHub Pages all serve correctly — **production is not
affected by any of this.** It only bites locally.

If the hero ever looks wrong, double-click **`diagnose.html`**. It reports the
protocol, the exact URL it's looking for, whether frames 001/140/278 load,
whether canvas drawing works, and whether `index.html` on disk is current.

## 2. Deploy (5 min, free)

**Netlify Drop — fastest**

1. https://app.netlify.com/drop
2. Drag the folder `20 days of posting` onto the page
3. Live in ~30 seconds at `random-name.netlify.app`
4. Make a free account when prompted to keep the URL

**Vercel:** https://vercel.com/new → drag → deploy.

To update: drag the folder again (Netlify: Site → Deploys → drag).

## 3. Custom domain (10 min, ~$12/yr)

1. Buy the domain (Cloudflare or Namecheap are cheapest)
2. Netlify → Site settings → Domain management → Add domain
3. Paste the two DNS records into your registrar
4. HTTPS is automatic and free

## Ship checklist

- [ ] `npx serve` and check: hero paints instantly, scrubs smoothly both
      directions, board tiles are in order, lightbox opens and closes
- [ ] Check on your phone — hero should use every 4th frame, board is 1 column,
      tile titles are visible without hovering
- [ ] Delete `_DELETE-ME/` (18MB of superseded files)
- [ ] Decide on `hero-graded.mp4` — see below
- [ ] Deploy
- [ ] Paste the URL into a chat to confirm the share preview image
- [ ] Post it

## What's in the folder

| Path | What | Weight |
|---|---|---|
| `index.html` | The entire site | 42KB |
| `ezgif-508b692ec4cdf7b9-jpg/` | 278 hero frames, 1920×1080 | 18MB |
| `assets/hero-graded.mp4` | Original film master | **33MB** |
| `assets/preview-hero.mp4` | Board tile loop | 513KB |
| `assets/poster-small.jpg` | Board tile poster | 20KB |
| `assets/og.jpg` | Social share image | 157KB |
| `day-01/index.html` | Like button piece | 18KB |
| `diagnose.html` | Preview troubleshooter | 5KB |

**Critical path to first paint: one 148KB frame.** The rest of the sequence
streams behind it, coarse-to-fine.

### The 33MB question

`hero-graded.mp4` is no longer the hero — the frames are. It survives only
because the board's first tile opens it in the lightbox, which means clicking
that tile downloads 33MB.

If you want the deploy lean, change one line in the `WORK` array in `index.html`:

```js
// from
{ title: 'Restore a premium', …, full: 'assets/hero-graded.mp4', ratio: 16/9 },
// to — drop `full`, so the lightbox plays the 513KB preview instead
{ title: 'Restore a premium', …, ratio: 16/9 },
```

Then keep `hero-graded.mp4` outside the site folder as your master. Deployed
weight drops from ~51MB to ~19MB.

Left as-is for now because it's your call, not mine.

## Adding new work

Find the `WORK` array in `index.html` and add one line:

```js
{ title: 'Name', cat: 'images', type: 'image', src: 'assets/your-file.png', ratio: 1 },
```

- `type`: `image` · `video` · `gif` · `live` (a self-contained HTML page)
- `cat`: images · videos · gifs · tools · agents · micro · play
- `ratio`: width ÷ height — the board uses it to balance columns *without
  measuring the DOM*, so it must be roughly right or the layout skews

## How the hero works, in one paragraph

278 JPEG frames drawn to a canvas, indexed by scroll position. It is not a video,
deliberately: `video.currentTime = x` is an async seek the decoder cannot service
once per scroll frame, so the browser drops them — that's what made every earlier
version feel laggy, and it's the operation rather than the file, so re-encoding
never fixed it. Drawing an already-decoded image is a copy. Frames load
coarse-to-fine so scrubbing works within a second and refines silently, and
`img.decode()` is called on load so decoding never happens inside the scroll path
(that one detail is worth 111ms → 24ms of frame time — don't remove it).
