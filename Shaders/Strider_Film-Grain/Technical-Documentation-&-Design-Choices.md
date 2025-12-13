# Strider_Film Grain – Technical Documentation & Design Choices

This document explains the key implementation decisions and how each technique contributes to the final visual quality.

## Core Philosophy
The goal was to create the most realistic possible film grain effect **within PPSSPP’s strict limitations**:
- Only three built-in samplers (no custom noise textures allowed)
- GLSL ES 2.0 / GLSL 1.00 syntax
- Single full-screen pass (initially)
- Must run efficiently on mobile devices

All noise is therefore fully procedural using a high-quality integer hash.

## 1. Base Noise Generation – PCG Hash
- A compact Permuted Congruential Generator variant.
- Chosen over classic sin/dot hashes or older Wang hash for superior randomness, avalanche, and lack of visible patterns.
- Returns values in [-0.5, +0.5] for symmetric additive noise.

## 2. Block Quantization + Centering
- `floor(pixelPos / size)` groups pixels into square blocks → each block gets identical noise → visible clumps.
- Seed placed at block center (`+ size * 0.5`) for more uniform distribution.

## 3. Multi-Octave Layering (Coarse + Fine)
- Two separate layers:
  - Coarse: ~3× larger block size, weighted 65%
  - Fine: base user size, weighted 35%
- Result: large soft dye-cloud-like structures with fine detail on top → much richer texture than single-frequency noise.

## 4. Smooth Temporal Animation (3D Offset + Sub-frame Interpolation)
- Classic problem: changing noise every frame causes “sparkling” or “boiling”.
- Solution (inspired by Matt DesLauriers / Martins Upītis):
  - Sample two offset 3D coordinates (current frame and next)
  - Linearly interpolate based on sub-frame fraction (`fract(time * rate)`)
- Produces gentle gliding transitions → buttery-smooth flicker even at 24–30 Hz.

## 5. Rotated Sampling (3 Angles)
- Even excellent hashes can show faint directional artifacts when quantized.
- We rotate the pixel position by three carefully chosen non-symmetric angles (~0°, 23.5°, 46.9°), compute full layered noise for each, then average.
- Cancels out any diagonal or axis-aligned patterns → perfectly isotropic grain.

## 6. Midtone-Dependent Intensity
- Real film grain is exposure-dependent – strongest in midtones.
- Curve: parabolic shape peaking at luma = 0.5, raised to a controllable exponent.
- `Midtone Bias = 0`: uniform grain
- `Midtone Bias = 1`: natural film-like response
- `Midtone Bias = 2`: extreme concentration in midtones
- Implemented safely (clamped base to avoid pow(0, negative) issues).

## 7. Blending
- Simple multiplicative falloff: `noise * (luma * (1-luma) * 4.0)`
- Naturally reduces intensity in deep shadows and bright highlights.
- Additive application keeps the effect subtle and integrated.

## Performance Impact
- 9 hash calls per pixel (3 rotations × 3 layers with temporal offset).
- Still very lightweight – runs smoothly on mid-range phones and older PCs.
- All operations are branch-free and use only basic arithmetic.

## Why Not Other Approaches?
- **Texture-based blue noise / scanned grain**: Impossible in PPSSPP (no custom texture loading in post-shaders).
- **Simpler hashes**: Visibly worse patterns.
- **Single-layer noise**: Flat and synthetic-looking.
- **No temporal smoothing**: Harsh flickering.

## Result
The combination of these techniques produces grain that is:
- Richly textured and clustered
- Directionally neutral
- Temporally fluid
- Brightness-responsive

It closely approaches the look of professional film grain overlays (Dehancer, Capture One) while remaining fully compatible with PPSSPP’s constraints.

Future possible extension: a two-pass version for even finer control and optional SSAA on the noise field.

Author: Tibor Harsányi (StriderTibe) – December 2025