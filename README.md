# `@thup-ai/spot-heal`

**Zero-dependency, pure-TypeScript 4K Spot Healing Brush & Clone Stamp pixel engine for browsers, Web Workers, and Node/Bun.**

[English](./README.md) · [简体中文](./README.zh-CN.md) · [Try Live in THUP.AI Workbench](https://thup.ai) · [Engineering Notes](https://github.com/thup-ai/imaging-engineering)

![@thup-ai/spot-heal live 1:1 execution benchmark](./assets/spot-heal-demo.jpg)

---

## Why This Exists

Most JavaScript photo-editing tools either ship multi-megabyte WASM/OpenCV builds or run slow single-stage inpainting that stalls browsers for 20+ seconds on 4K photographs.

`@thup-ai/spot-heal` is extracted directly from **[THUP.AI](https://thup.ai)**'s client-side photo retouching workbench. It operates on a tight local ROI crop inside a Web Worker with **zero DOM dependencies**, **zero WASM**, and **zero runtime npm dependencies**:

1. **Hairline specks & dust (`maxInscribedRadius <= 5 px`)**:
   - **Telea Fast Marching Method (FMM, 2004)** + perimeter-matched monochrome film grain synthesis so tiny dust spots don't leave plastic smooth dots.
2. **Medium / large blemishes & strokes (`maxInscribedRadius > 5 px`)**:
   - **Compact holes**: Two-stage coarse-to-fine local-ring collar-SSD donor search with smooth-zone early exit.
   - **Elongated & border strokes**: Criminisi-inspired onion-peel exemplar synthesis (isophote priority preserves straight edges, stripes, collars, and architectural lines).
   - **Seamless illumination matching**: Two-level coarse-to-fine warm-started **Red-Black SOR Poisson solver** ($\Delta u = \mathrm{div}(\nabla \text{donor})$) with Neumann boundary handling at image/alpha edges so there are zero edge halos.
3. **Clone Stamp**:
   - `blend: "normal"` — direct alpha-feathered donor copy (`opacity * brushAlpha`).
   - `blend: "heal"` — Poisson seamless Healing Brush using an explicitly sampled donor offset.

### Production Performance (4K Images, Pure JS / Web Worker)
- **4K `r = 180` blemish stroke**: `~40 ms`
- **4K `500 × 500` large paint-over**: `~170–210 ms`
- **Zero memory spikes**: Only allocates the tight local ROI buffer around the brush stroke (no full-frame 64 MB copies).

---

## Usage

```ts
import {
  applySpotHealRoi,
  blitRectRgba,
  extractRectRgba,
  rasterizeStrokeMask,
  spotHealSearchPad,
} from "@thup-ai/spot-heal";

// rgba: Uint8ClampedArray (width * height * 4) from ImageData / Canvas / sharp
const points = [
  { x: 420, y: 310 },
  { x: 465, y: 318 },
];
const radius = 14;
const hardness = 0.8;

const mask = rasterizeStrokeMask(
  points,
  radius,
  hardness,
  width,
  height,
  spotHealSearchPad(radius),
);

if (mask) {
  const roi = extractRectRgba(rgba, width, mask.roiRect);
  applySpotHealRoi(
    roi,
    mask.roiRect.width,
    mask.roiRect.height,
    mask.alpha,
    mask.binaryMask,
    mask.maxInscribedRadius,
  );
  blitRectRgba(rgba, width, mask.roiRect, roi);
}
```

### Clone Stamp Example

```ts
import {
  applyCloneStampRoi,
  blitRectRgba,
  extractRectRgba,
  rasterizeStrokeMask,
} from "@thup-ai/spot-heal";

const mask = rasterizeStrokeMask([{ x: 300, y: 200 }], 24, 0.7, width, height, 8);
if (mask) {
  const roi = extractRectRgba(rgba, width, mask.roiRect);
  applyCloneStampRoi(
    rgba,
    width,
    height,
    roi,
    mask.roiRect,
    mask.alpha,
    mask.binaryMask,
    -60, // sourceOffsetX
    -20, // sourceOffsetY
    1.0, // opacity
    "heal", // "normal" | "heal" (Poisson seamless)
  );
  blitRectRgba(rgba, width, mask.roiRect, roi);
}
```

---

## Run Tests

```bash
bun test
bun run build
```

---

## License

[MIT](./LICENSE) — Built and open-sourced by **[THUP.AI](https://thup.ai)**. Try the full 4K restoration and local retouching workbench live at **[https://thup.ai](https://thup.ai)**.
