# Citadel of the Azure Tide

A self-contained, single-file **WebGL 2** voxel artwork depicting a terraced Mediterranean cliffside harbor sanctuary and celestial lighthouse rising out of an endless sea—built in pure HTML, CSS, JavaScript, and GLSL with zero external dependencies (~645 KB offline `index.html`).

**[Launch Live Demo](https://sear-x.github.io/citadel-of-the-azure-tide/)**

<p align="center">
  <a href="https://sear-x.github.io/citadel-of-the-azure-tide/">
    <img src="docs/preview.png" alt="Citadel of the Azure Tide at sunset with lighthouse beam, armillary sphere, windmill, and island reflection" width="920">
  </a>
</p>

## Scene and Features

- **Architectural Landmarks:** Octagonal travertine-and-terracotta Astral Lighthouse with rotating crystal Fresnel beacon and verdigris cupola; adjacent Observatory crowned by a spinning golden armillary sphere; triple cobalt-domed Aegean chapel with bell-gable; sixteen terraced coastal villas with balconies, pergolas, and flower boxes; 5-arch limestone aqueduct feeding a tiered waterfall and waterwheel; ridge windmills; 3-arch harbor bridge; and a natural limestone sea-arch.
- **Voxel Ocean and Reflections:** Half-resolution planar water reflections with mosaic ripple refraction, depth-based turquoise-to-sapphire absorption, animated seabed caustics over sunken marble columns, boat wakes, shoreline surf, and distant caldera islands.
- **24-Hour Cycle and Volumetric Beacon:** Continuous solar/lunar lighting (`Dawn`, `Day`, `Sunset`, `Night`, interactive 24-hour scrubbing, and *Let time pass*), casting 4096px Vogel-PCF shadows, volumetric lighthouse beams, crepuscular god rays, and close-up depth of field.
- **Four Seasonal Waves:** Radial transitions sweeping outward from the lighthouse across **Spring** (blossoms and bougainvillea), **Summer**, **Autumn** (amber foliage and falling leaves), and **Winter** (Aegean snowfall, Mistral sea-spray, and glowing villa hearths).
- **Living Ecosystem and Spatial Audio:** Moving lateen sailboat, cove rowboat with dipping oars, moored fishing craft, leaping southern-bay dolphins, submerged manta ray and reef fish, soaring seagulls, dawn/sunset chapel bell, and embedded offline Web Audio soundscapes that duck cleanly near active landmarks.

## Controls

| Input | Action |
|---|---|
| Drag / 1-finger drag | Orbit camera |
| Scroll / Pinch / `+` `-` | Zoom in and out |
| Right-drag / Shift-drag / 2-finger drag | Pan camera |
| Arrow keys | Fine orbit adjustments |
| `H` | Hide or restore UI controls |
| `Esc` | Close open popover menu |

Menu controls inside the interface include camera presets (**Whole island**), **Let time pass**, **Orbit slowly**, **Rebuild the citadel**, and **More > Coastal sound** / **Acoustic music** volume controls.

## Rendering Pipeline

| Stage | Implementation Details |
|---|---|
| Voxel Volume & Meshing | `288 x 216 x 288` voxel grid partitioned into `3 x 3 x 3` frustum- and direction-culled chunks with 8-byte packed vertices and anisotropy-free AO quad triangulation |
| Precomputed Lighting | Half-resolution 3D flood-filled local light (`uLV`) and multi-pass voxel albedo color-bounce (`uBV`) volumes |
| Shadows & Reflections | Cached `4096 x 4096` directional shadow map with Vogel-disk PCF plus dedicated half-res planar ocean reflection FBO |
| HDR & Post-Processing | `RGBA16F` 4x MSAA HDR target, 6-level dual-filter bloom, radial god rays, close-up depth of field, and adaptive resolution scaling |
| Offline Audio Engine | Locally mastered Web Audio spatial effects and acoustic music embedded directly inside `index.html` (zero runtime network calls) |

## Run Locally

No build step, package manager, or local server is needed:

1. Clone or download this repository.
2. Open [`index.html`](index.html) directly in any WebGL 2-capable browser (Chrome, Edge, Firefox, or Safari).
3. Open **More > Coastal sound** in the viewport UI to enable spatial audio and acoustic music.

## Licensing and Audio Attribution

- **Source Code:** Provided for personal, educational, and open showcase use.
- **Embedded Audio Assets:** Sound effects and acoustic music were generated using [ElevenLabs](https://elevenlabs.io) under a paid subscription and are embedded strictly as an integral part of this interactive artwork. They may not be extracted or redistributed as standalone stock audio, sound packs, or music libraries.
