# Anti-aliasing, sharpening, and bloom

Start with one AA shader. Check diagonal edges and small text in a scene you know before adding sharpening. When using grain, put it near the end of the chain.

## FXAA Enhanced

Use **Edge Sensitivity** to control how many edges are picked up. Raising it can smooth more edges and soften details. **Quality** limits the number of steps the shader takes to look for the end of an edge. Try the default of 5 for both before changing either.

## LXAA Anti-Aliasing

Lower **Edge Threshold** to pick up more edges. Leave **Line Check (0=Off, 1=On)** on if you want extra smoothing on long edges. If the picture looks too soft, lower **Global Strength**. **Blur Amount** controls the weight given to the neighboring samples on detected edges.

## AMD FidelityFX CAS

CAS is a sharpening pass. Lower **Intensity** first if outlines or HUD text look harsh. **Contrast** sets how aggressively the sharpening kernel responds. Zero **Intensity** disables the sharpening.

## Simple Bloom

**Threshold** controls which highlights contribute to the glow. Raise it if too much of the scene glows. Use **Radius** to spread the glow and **Intensity** to set how strongly it blends into the image.

[Desktop installation](https://github.com/Tibbee/PPSSPP_Shaders#install-on-desktop)
