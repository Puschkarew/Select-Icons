# Select Icons - Watch Grid Parity (Canvas)

Desktop-first playground focused on Apple Watch-like grid dynamics.

## Run locally

```bash
cd "/Users/vladimirpuskarev/Library/Mobile Documents/com~apple~CloudDocs/Codex/Select Icons"
python3 -m http.server 4173
```

Open [http://localhost:4173](http://localhost:4173) for the full editor, or [http://localhost:4173/embed.html](http://localhost:4173/embed.html) for the canvas-only widget.

## Embed on your site

Use [`embed.html`](embed.html) inside an `iframe` so the grid fills a square region (the scene uses `min(100vw, 100vh)` within the iframe’s viewport).

Example:

```html
<iframe
  src="https://your-host.example/embed.html"
  title="Watch grid"
  width="100%"
  style="max-width: min(100vw, 100vh); aspect-ratio: 1; border: 0; display: block"
></iframe>
```

The dev server (`python3 -m http.server`) does not send `X-Frame-Options`, so embedding works locally. On production hosting (Netlify, Vercel, S3, etc.), do **not** enable a blanket “deny framing” policy. If you need to restrict who may embed the page, set a CSP header such as:

`Content-Security-Policy: frame-ancestors 'self' https://your-domain.com`

Bundled icons load from [`icons/manifest.json`](icons/manifest.json) and the listed SVG files under [`icons/`](icons/). When you add new SVGs, append their filenames to the manifest (sorted names are a good convention).

**Embed behavior:** `embed.html` uses a fixed default look (no control panel). It does not read or write `localStorage` for colors or icon packs; parameters and colors come from the built-in defaults and the `icons/` bundle.

## Behavior model

- Infinite hex field in world coordinates.
- Drag pans a single continuous field (no page snaps, no runtime re-pack).
- Continuous radial scaling:
  - larger near center,
  - smaller toward edges.
- Far icons shrink based on distance from center and quickly collapse near the perimeter (no edge-cutoff pop).
- Radial warp via LUT integral to keep field deformation smooth.
- Deterministic neighbor-relax near focus (2 passes) to preserve visual gap.
- Inertia with ease-out damping and no bounce.

## Controls

- `bubbleSize` (`40..184`)
- `peripheralScale` (`0.12..1.10`)
- `centerScale` (`0.95..3.60`)
- `focusRadius` (`140..840`)
- `farFadeStartRatio` (`0.20..1.20`, percentage of center-to-corner radius where fast shrinking starts)
- `gapPx` (`1..100`)
- `follow` (`0.08..0.90`)
- `inertia` (`0.82..1.96`, safe-decay remap in runtime)
- `Scene background color`
- `Circle color`
- `Icon tint color`
- `Upload SVG icons` (custom pack up to 256 SVG files)
- `Reset icons` (back to default circle rendering)

Color settings are saved automatically in `localStorage`.

## Debug API

Open DevTools console:

```js
window.__watchGridMetrics.getFrameMetrics();
```

Returns:

- `overlapCount`
- `minGap`
- `gapByRing` (`center`, `mid`, `edge`)
- `cameraSpeed`
- `easeMonotonicity`
- `visibleCells`

Additional helpers:

- `window.__watchGridMetrics.getIconPackInfo()`
- `window.__watchGridMetrics.getColorSettings()`
- `window.__watchGridMetrics.sampleVisibleIconStats(1024)`
