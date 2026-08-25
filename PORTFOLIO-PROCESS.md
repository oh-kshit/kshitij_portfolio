# The AI Creative Portfolio — Process

> Goal: not a portfolio *of* your work — a portfolio that is itself the proof.
> Ultra-real visuals, smooth scroll, storytelling that builds curiosity.
> Every asset, every line of copy, every interaction: made through AI. That's the story.

---

## Phase 0 — The story before the site (1 evening, no tools)

A scroll portfolio is a film. Write the script first or the scroll is just decoration.

Decide the narrative arc. A strong one for you:

1. **Void** — pitch black, one line: "I don't code. I direct." (curiosity)
2. **The spark** — a prompt appears, types itself out… and the thing it describes materializes on screen (the magic moment)
3. **The proof** — 20 days, 20 pieces, shown as artifacts floating in the void
4. **The process** — how a designer directs AI: iterate, reject, refine (your Day 1 iteration history is literally this story)
5. **The invitation** — "Day 21 could be your project." Contact.

Write this as 5 scenes on paper. Each scene gets: what's on screen, what the user feels, one line of copy max.

**Deliverable:** a scene-by-scene scroll script. I can draft this with you in one session.

---

## Phase 1 — Art direction (1 day)

Lock the visual language before generating anything, or the assets won't feel like one world.

- **World:** pitch black void. Objects float. Nothing sits on a surface.
- **Materials:** liquid chrome / iridescent metal (your reference). This is the signature.
- **Type:** one display serif (Instrument Serif italic for story lines) + Inter for UI. White + silver only.
- **Motion rule:** nothing moves unless scroll moves it. Scroll = time. This single rule creates the "smooth, intentional" feel.

**AI tool:** Midjourney or Firefly → generate a 6-image moodboard with one locked prompt style. Keep the exact prompt text — it becomes your "brand prompt."

---

## Phase 2 — Asset generation (2–3 days)

This is where "made through AI" becomes visible quality. Real renders, not CSS fakes (we proved this the hard way).

**Hero + section objects (static):**
- Tool: Midjourney / Firefly / Flux
- Brand prompt template:
  `[object], liquid chrome, iridescent holographic metal, floating, pitch black background, studio lighting, octane render, ultra detailed, 8k`
- Generate: a chrome heart (Day 1 callback), a chrome "20", abstract shapes for section breaks, a chrome cursor/hand for the contact scene
- Upscale everything (Magnific / Topaz / Midjourney upscale). Export PNG, transparent or black bg.

**Motion loops (the wow):**
- Tool: Runway / Kling / Seedance — feed the PNG, prompt: "slow rotation, floating, studio reflections moving across chrome surface, seamless loop, black background"
- 4–6 seconds, seamless loop. Export highest quality.
- These become **scroll-scrubbed videos**: the scroll bar drives the rotation. This is the single most premium-feeling technique on the web (Apple's trick).

**Optional true-3D piece:** one GLB via Blender (thin-film iridescence material) or Luma/Meshy (AI text-to-3D) for a section where the user can drag-rotate an object. One is enough.

**Copy:** written with me — short, confident, curiosity-first. Every scene one line.

---

## Phase 3 — Build (2–4 days, with me)

Single-page site. I build it, you direct.

**Tech stack (all free, all in one HTML file or small repo):**
- **Lenis** — buttery smooth scroll (this is what "smooth" actually is)
- **GSAP + ScrollTrigger** — pinning scenes, scrub-linking animation to scroll position
- **Scroll-scrubbed video / image sequences** — your chrome loops tied to scrollbar
- `<model-viewer>` — only if we do the drag-rotate GLB piece

**The 6 storytelling techniques we'll use (in order of impact):**
1. **Pinned scenes** — screen locks while the story beat plays out, then releases
2. **Scrub-linked video** — chrome object rotates exactly with your finger/wheel
3. **Typed prompt reveal** — the "spark" scene: prompt text types, artifact fades in
4. **Parallax depth** — background particles drift slower than foreground objects
5. **Text mask reveals** — lines of copy slide out of nothing, letter by letter
6. **The gallery as constellation** — 20 pieces floating in z-space, scroll flies through them

**Performance rules (non-negotiable for "ultra HD but smooth"):**
- Videos: WebM, max 1080p, under 5MB each; images: AVIF/WebP
- Only `transform` and `opacity` animate. Never width/top/blur on scroll.
- Lazy-load everything below scene 2. Target 60fps on a mid phone.
- `prefers-reduced-motion` fallback.

---

## Phase 4 — Ship & tell (1 day)

- Host on GitHub Pages or Vercel (free, custom domain optional)
- OG image = your best chrome render, so every share looks premium
- Launch post = the meta-story: "I built my portfolio without writing code. Here's how I directed AI through it." Thread with process screenshots — the iterations, the rejections, the hotel-reflection fail. The mistakes are the content.

---

## Division of labor

| You (the director) | Me (Claude) |
|---|---|
| Approve the scroll script | Draft the scroll script + all copy |
| Generate assets in Midjourney/Runway (I write every prompt) | Write the exact prompts, review outputs against art direction |
| Taste calls: reject/approve each scene | Build the entire site: Lenis + GSAP + scenes |
| Record & post | Optimize, test, prep captions |

## Order of operations (realistic: ~1 week alongside the 20 days)

1. Scroll script (with me) → 2. Moodboard + brand prompt → 3. Generate hero assets → 4. I build scenes 1–2 with placeholder assets → 5. Swap real assets in → 6. Build remaining scenes → 7. Performance pass → 8. Ship.

Start point when ready: say **"draft the scroll script"** and we do Phase 0 together.
