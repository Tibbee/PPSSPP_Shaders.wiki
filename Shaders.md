# Strider_Film Grain

Choose **Strider Atmospheric Grain - HQ** or **Strider Atmospheric Grain - Performance** in **Display layout & effects**. Start at the defaults and put grain after any anti-aliasing or sharpening. Those effects can smooth out or accentuate the grain if they run after it.

## HQ or Performance?

**HQ** measures grain size in output pixels. Use it when you want the grain to look about the same size on screen as you change PPSSPP’s internal resolution.

**Performance** measures grain size in input texels. It does less work per fragment, and grain will look coarser when a low-resolution input is enlarged. Try it if HQ is too slow on your device.

## Controls

| Setting | Range | Default | What it changes |
| --- | --- | --- | --- |
| Grain Strength | 0–2 | 0.65 | How visible the grain is. Set it to 0 to turn it off. |
| Grain Coarseness | 0.5–8 | 1.35 | The base size of the grain. Higher values make the grain coarser. |
| Grain Motion Rate | 0–60 | 30 | How quickly the pattern changes at normal speed. At 0 the pattern and exposure flicker both stop moving. |
| Exposure Bias | −1 to 1 | −0.35 | Negative values restrict the effect to darker shades. Positive values move it toward highlights. Set it to 0 for an even tonal mask. |

If the grain catches your eye during gameplay, lower **Grain Strength** first. If it looks too fine on a large screen, raise **Grain Coarseness** a little at a time.

The old **Strider_Film Grain** entry used a different set of sliders. After upgrading, select HQ or Performance and set the controls again.

See [Technical design](<Technical-Documentation-&-Design-Choices>) for the layer sizes, timing, and blending.
