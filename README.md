# ASTRIS v2 — Zero-Image NASA Constellation Atlas

Single-file, mobile-first editorial constellation atlas crafted under the **Create Anything (Zero-Slop Editorial)** standard — zero external images, zero frameworks, capped `devicePixelRatio <= 1.75`, locked 60fps on Vivo Y35 (`360px`).

## Highlights (v2)
- **Editorial Typography**: `Cormorant Garamond` (light/italic display wordmarks & subtitles) paired with `JetBrains Mono` (`tabular-nums` telemetry & coordinates).
- **1,500 Multi-Layer Parallax Stars**: Batched far-dust field + mid drifting stars + near soft-glowing anchor stars using pre-rendered offscreen radial glow sprites (`drawImage`, zero per-star `shadowBlur`).
- **5 Scroll-Snap Sections & Crisp Color Flips**:
  1. `ORION` (`#060b18` — *"The Hunter · 1,344 ly"*)
  2. `CASSIOPEIA` (`#210918` — *"The Queen · 54 ly"*)
  3. `SCORPIUS` (`#091e4a` — *"The Scorpion · 550 ly"*)
  4. `CYGNUS` (`#052026` — *"The Northern Cross · 2,615 ly"*)
  5. `BUILD` (`#f4efe6` — warm cream with dark serif ink & refined `z-index: 20` studio card)
- **Spring Physics & Audio**: Damped spring-back finger parallax tilt, deliberate radial warp explosions between sections, press-and-hold star telemetry readout, tap-to-launch meteor + pentatonic Web Audio chimes, and working `SAVE PNG` export.

## Local Preview
```bash
python3 -m http.server 8090 --bind 127.0.0.1 --directory ~/astris-atlas
```
