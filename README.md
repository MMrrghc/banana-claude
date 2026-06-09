# banana-claude

A dark, editorial product showcase for **GROVE — Field Cabinet 01**, a handcrafted wooden camping cabinet. Built with scroll-driven canvas animation across 192 frames extracted from a deployment film, four selectable wood finishes, and frosted-glass UI panels.

## Live

Open `index.html` in a modern browser. For best results use a local server (Live Server in VS Code, or `python -m http.server`), since `backdrop-filter` and image decoding behave better under `http://` than `file://`.

## Stack

Plain HTML / CSS / JS — no framework, no build step. Fonts via Google Fonts (Fraunces, DM Sans, JetBrains Mono).

## Structure

```
index.html              The page (single file, ~95 KB)
frames/                 192 JPGs at 24 fps for the scroll-driven sequence
products/               4 finish variant images (Obsidian / Pale Oak / Honey Cherry / Walnut)
versions/               Snapshots of major iterations (v00, v01, v02, …)
.claude/skills/         Anthropic frontend-design skill (project-scoped)
```

## Key features

- **Scroll-driven canvas animation** — 192 frames mapped to scroll progress, with five chapter overlays (Closed → First Hinge → Wings Out → Console Set → Ready)
- **Four-finish swatch crossfade** — variant images crossfade on click; arrows + keyboard arrows also navigate
- **Lifestyle gallery** — frosted-glass tab strip, atmospheric hero with parallax background-position, three detail cards, four-step process timeline
- **Frosted-glass nav + side panels** — `backdrop-filter: blur()` on a fixed pill nav and three sticky side cards (chapters / live stats / reserve)

## Live deployment

Auto-deployed to **[campingbox.netlify.app](https://campingbox.netlify.app/)** via Netlify — every push to `main` triggers a redeploy.

## Iterations

See `versions/` for snapshots:

- `v00` — initial release (with Hero section)
- `v01` — removed Hero, added Finish swatches, NT$ pricing
- `v02` — Lifestyle Gallery + 3D isometric dimension diagram
- `v03` — first-load UX: non-blocking loader pill + `nearestLoaded()` fallback
- (current `index.html`) — same as v03

## Credits

Built in collaboration with [Claude Code](https://claude.com/claude-code) using the `frontend-design` Anthropic skill. Source video and product variant imagery generated separately and processed via `ffmpeg`.
