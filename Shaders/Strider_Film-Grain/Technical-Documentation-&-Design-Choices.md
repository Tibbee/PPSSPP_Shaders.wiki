# Strider_Film Grain – Technical Documentation & Design Choices

HQ and Performance each read the source color once. The rest of the effect is calculated from screen coordinates, time, and the four shader settings. This page refers to Atmospheric Grain. The [user guide](Shaders) lists the current controls.

## Coordinate space

HQ divides the input UV by `u_pixelDelta`, so the grain is measured in pixels of the pass output. Performance uses `u_texelDelta`, so it is measured in texels of the pass input. The result can depend on where the shader sits in the chain because a preceding pass can change its input resolution.

## Grain layers

Both shaders combine a fine layer with two broader layers. The broader cells are larger and use different coordinate transforms, so their boundaries do not all follow the same grid. A small pattern inside each fine cell adds detail. HQ evaluates ten hashes per fragment, while Performance uses eight and holds the fine subcell pattern between steps.

## Animation

The noise layers interpolate between hash states using PPSSPP’s VBlank counter. The frame seed wraps every 289 grain steps, which is about 9.6 seconds at the default rate of 30. The fine hash also repeats every 289 cells along each axis. The other layers and the faint whole-image flicker make the final image more complex than that one layer. A motion rate of zero freezes both the grain and flicker.

## Brightness and color

Exposure Bias applies a luminance mask. Zero leaves the mask even across tones, while either sign narrows the affected range toward the selected end. The grain amplitude still depends on the source color. A small lift lets the pattern show near black, and a little of each broader layer is mixed into the green or blue channel for color variation.

[Source shaders](https://github.com/Tibbee/PPSSPP_Shaders/tree/main/shaders/custom)
