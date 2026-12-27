# Shahzada

A single-file offline HTML5 Mughal cinematic action-platformer (**v67 — 2D & 3D PBR + Atmospheric FX**).

**Play live:** https://monav26.github.io/shahzada/

## Highlights
- **12 Stages:** River Wall, Shalimar Gardens, Mirror Hall, Stepwell, Night Camp, Diwan, Treasury, Rose Garden, Desert, Frozen Pass, Jungle, and Finale.
- **Horseback Royal Rides:** Dynamic mounted journeys linking the campaign every two stages plus a dawn ride to Agra, with galloping, obstacle jumping/ducking, melee clashes, and thrown daggers.
- **Toggleable 2D / 3D Mode:** Built-in Three.js 2.5D/3D stonework renderer covering all 12 stages — press **`3`** anytime to switch between classic 2D and 3D.
- **v67 PBR, Atmospheric & Post-FX Pipeline (press `4` to toggle live):**
  - Procedural noise (`hash2`, `vnoise2`, tileable `fbm2`, `ridge2`)
  - Normal maps, roughness maps, and crevice/corner ambient occlusion
  - Procedural equirectangular HDRI sky via `PMREMGenerator`
  - Soft directional shadows (`PCFSoftShadowMap`) + pooled flickering torch `PointLight`s
  - Planar floor reflections on wet stone, marble, gold, and ice stages
  - Subsurface scattering on ice, foliage, and silk banners
  - Biome-aware environmental particles, enhanced volumetric light shafts, velocity-triggered motion blur, and ACES Filmic + split-tone color grading
- **Cross-Platform Performance Scaling:** Smart mobile/tablet `RS_CAP`, tiered shadow maps & particle counts, software-WebGL auto-fallback to 2D, and a lightweight 2D lighting/grade fast path on low-power phones and software compositors.
- **Procedural Web Audio Soundtrack & SFX:** Synthesized ambient music and combat audio with zero external dependencies.
- **Full Input Support:** Keyboard, gamepad, and responsive mobile touch controls.
