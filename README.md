# Beyond the Sky — Master Visual Design
### New Year 2027 interactive experience · designed & engineered by Shahin

A layered, animation-ready cinematic sky environment: deep midnight-blue night above
the clouds, a luminous crescent moon, volumetric cloud banks at three depths, a
starfield, distant nebulae, champagne-gold floating particles and occasional
shooting stars.

## Layer stack (back → front)

| # | Layer | File | Transparency | Parallax depth |
|---|-------|------|--------------|----------------|
| 1 | Base sky background | `assets/sky/base-sky.svg` | opaque | 0 (fixed) |
| 2 | Distant nebula | `assets/nebula/nebula-layer.svg` | opaque canvas | 2 px |
| 3 | Background stars | `assets/stars/starfield.svg` | near-black canvas, 3 twinkle bands | 3 px |
| 4 | Crescent moon | `assets/moon/crescent-moon.svg` | transparent | 2 px |
| 5 | Moonlight / atmospheric glow | `assets/moonlight/moon-glow.svg` | transparent, screen-blend | 2 px |
| 6 | Distant clouds | `assets/clouds-distant/distant-clouds.svg` | transparent | 5 px |
| 7 | Midground clouds | `assets/clouds-mid/midground-clouds.svg` | transparent | 12 px |
| 8 | Foreground clouds | `assets/clouds-foreground/foreground-clouds.svg` | transparent | 24 px |
| 9 | Golden floating particles | `assets/particles/golden-particles.svg` | transparent, screen-blend | 16 px |
| 10 | Shooting stars | `assets/shooting-stars/shooting-stars.svg` | transparent, screen-blend | 3 px |

All layers share one visual grammar: Gaussian-blurred volumetric puffs, cool
`#3A3E68 → #575B90` cloud bodies with champagne-gold (`#C9B98E → #F5E6C8`)
moonlit rims facing the moon, no hard edges anywhere.

## Composition

- **Desktop 16:9** — canvas 3840 × 2160 (SVG viewBox; render at any resolution).
- **Mobile 9:16** — canvas 1440 × 2560. Same layer identity; the moon sits at
  `background-position: 6% 14%` in both, so the single viewBox re-crops gracefully.
- **Upper center** — intentionally star-thin, cloud-free zone (~x 30–70%, y 16–46%)
  reserved for the animated developer signature and 2027 typography.
- **Lower center** — open below the foreground cloud line (~x 33–67%, y 62–94%)
  where the magical doorway emerges in the next scene.
- Toggle both zones with **Composition guides** in `index.html`.

## Color palette

| Name | Hex | Role |
|------|-----|------|
| Deep Midnight | `#080D1C` | sky zenith |
| Cosmic Blue | `#101B38` | mid sky |
| Royal Purple | `#252048` | horizon lift |
| Champagne Gold | `#D4AF37` | particles, rims, bloom |
| Starlight | `#F5E6C8` | stars, moonlit edges, shooting stars |
| Celestial Violet | `#8B5CF6` | nebula accents, atmospheric bloom |

## Animation behaviors (built in)

- Star twinkle — three staggered CSS keyframe bands (4.4 s / 6.2 s / 8 s).
- Golden particles — 260 particles, individual 9–20 s eased float loops, screen blend.
- Shooting stars — three trains on 9/13/17 s cycles, gradient trails, brief streaks.
- Cloud drift — distant 90 s, mid 64 s, foreground 42 s horizontal eased loops.
- Pointer parallax — 10 depth factors in `index.html`, translate scales 0–24 px.

## Three.js / GSAP integration notes

- Each layer is a standalone SVG → rasterize to PNG/WebP once, load as
  `THREE.Texture` on transparent plane geometry at increasing z, or animate as
  CSS background layers exactly as `index.html` does.
- Recommended GSAP timeline: moon-glow opacity pulse 0.85↔1 (yoyo, 6 s);
  foreground cloud dip on scene entry; particles drift on `transform`, never
  `background-position`.
- Mobile budget: cap particle draw to ~150, drop `mix-blend-mode: screen` to
  plain alpha, use 720p raster of distant layers.
- Camera move for the doorway reveal: slow dolly through layer z-planes —
  layers are independent and transparent, so no re-rendering is needed.

## Preview

Open `index.html`. Buttons switch 16:9 ↔ 9:16 and overlay the two protected
composition zones. translate scale 0–24 px, documented in the `layers` registry and applied via the
`parallax` object in the page's script.
