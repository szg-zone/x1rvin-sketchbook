# x1rvin-sketchbook

Standalone **Illustrations & Sketchbook** theatre showcase for **Sharvin Tejasvi**'s portfolio — a 4-act interactive stage featuring hand-drawn parting curtains, an infinite-loop gallery of **21 original drawings** from [`@sharvin.tejasvi`](https://www.instagram.com/sharvin.tejasvi/), and a live drawing pad.

- **Live site:** https://szg-zone.github.io/x1rvin-sketchbook/
- **Main portfolio:** https://szg-zone.github.io/x1rvin/

## The 4 Acts

1. **Act 1 — Stage Intro:** Ticket-rip entrance reveals hand-drawn curtains (`opening/`), a featured drawing, and jumps into the gallery or drawing pad.
2. **Act 2 — Illustration Wall:** Seamless infinite-loop marquee displaying all 21 self-hosted drawings with lightbox inspection and direct Instagram links.
3. **Act 3 — Live Sketchbook:** Interactive HTML5 `<canvas>` drawing pad with `Undo`, `Clear`, `Save PNG`, and `Pin to Inventory` tools.
4. **Act 4 — Notes & Contact:** Closing credits, Instagram highlight links, and a `Replay curtain` trigger (`closing/`).

## Structure

```text
.
├── .nojekyll              # Serve static files directly on GitHub Pages
├── assets/sketchbook/
│   ├── closing/           # Hand-drawn closing curtain WebP sequence
│   ├── drawings/          # 21 self-hosted original drawings (WebP)
│   ├── fonts/             # Local webfonts
│   ├── frames/            # Frame overlays
│   ├── opening/           # Hand-drawn opening curtain WebP sequence
│   ├── ripping/           # Ticket-rip animation sequence
│   └── stage/             # Closed/open curtains and stage props
├── data.js                # Shared portfolio dataset
├── index.html             # Complete 4-act stage markup, styles, and scripts
└── thumbs/                # Shared thumbnail assets (44 files)
```

## Local Preview

```bash
python -m http.server 4187
```

Open `http://127.0.0.1:4187` in your browser.

## Deployment

Hosted as a static GitHub Pages site from the `main` branch (`szg-zone/x1rvin-sketchbook`).
