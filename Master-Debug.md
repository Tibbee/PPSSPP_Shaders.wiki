# Master Debug Suite v2

Master Debug is an experimental inspection tool. Install it from `shaders/debug/` as described in the [README](https://github.com/Tibbee/PPSSPP_Shaders#install-on-desktop). Put it after the effect you want to inspect. **Split Screen** keeps the input on the left and shows the diagnostic on the right.

| Modes | What they show |
| --- | --- |
| 0–2 | Pass input, UV coordinates, and a checkerboard comparing input and output resolution |
| 3–8 | Edges, frequency, temporal difference, a mask, luminance, and the bound image inputs |
| 9–15 | Input texels and output pixels, their sizes and ratio, and a combined diagnostic view |
| 16–19 | Flip flag, VBlank and flip counts, sub-frame sweep, and video flag |
| 20–22 | Difference from PPSSPP’s source image, time delta gauge, and the 480 × 272 PSP grid |

For a quick check of an effect, use **20** after it. Identical areas are dark blue, with green or red showing larger differences. **22** draws the PSP grid even when PPSSPP renders the game at a higher resolution.

The flip indicator and time delta gauge (modes **16** and **21**) can show stale data in PPSSPP 1.20.4 when the previous-frame buffer is enabled. Mode **5** uses the previous chain output, which can include the overlay itself.
