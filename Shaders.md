# Strider_Film Grain

**Strider_Film Grain** is a high-quality, fully procedural post-processing shader for PPSSPP that adds realistic analog film grain to PSP games.

It is designed to run as a final pass at full display resolution, producing organic, temporally smooth grain that responds naturally to image brightness.

## Features
- Completely procedural (no external textures needed)
- Infinite non-repeating pattern at any resolution (1080p, 4K, etc.)
- Controllable grain size, intensity, flicker speed, and midtone emphasis
- Multi-layered (coarse + fine) grain for rich, film-like texture
- Smooth animation without “sparkling” or popping artifacts
- Rotation-averaged sampling for perfectly isotropic (directionless) grain
- Midtone-dependent intensity – strongest in midtones, naturally fades in deep shadows and bright highlights
- Lightweight and performant even on low-end devices

## Settings
| Setting              | Range      | Default | Description |
|----------------------|------------|---------|-------------|
| **Grain Strength**   | 0.0 – 1.0  | 1.0     | Overall intensity of the grain effect. 0 = off, 1 = full strength. |
| **Grain Size**       | 0.01 – 16.0| 1.0     | Physical size of grain clumps in screen pixels. Lower = finer grain, higher = larger clumps. |
| **Grain Frame Rate** | 0.0 – 60.0 | 30.0    | Animation speed in pattern changes per second. 0 = completely static (photographic look), 30–60 = classic film flicker. |
| **Midtone Bias**     | 0.0 – 2.0  | 1.0     | How strongly grain concentrates in midtones. 0 = uniform across all tones, 1 = natural film-like emphasis, 2 = almost exclusively midtones. |

Recommended starting points:
- Classic 35mm look: Strength 0.8–1.0, Size 1.0–1.5, Frame Rate 24–30, Midtone Bias 1.0
- High-ISO / gritty: Strength 1.0, Size 2.0–4.0, Frame Rate 30–60, Midtone Bias 0.8

## Compatibility
Tested and optimized for PPSSPP 1.17+ on Windows, Android, macOS, and Linux. Works on all backends (Vulkan, OpenGL, Direct3D).

Author: Tibor Harsányi (StriderTibe)  
