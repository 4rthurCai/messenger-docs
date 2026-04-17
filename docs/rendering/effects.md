---
sidebar_position: 8
---

# Effects

Effects are some visual effects applied after rendering a `REGL.group`. For example, we provide `gblur` effect which applies a [Gaussian Blur](https://en.wikipedia.org/wiki/Gaussian_blur) effect.

```elm
import REGL
import REGL.Effects as E

view = REGL.group [ ] [
    A,
    REGL.group (E.gblur 3) [
        C, D
    ],
    B
]
```

In this example, A and B are two other renderables. A will be rendered first on the main "palette", C and D will be rendered using another new palette. The new palette will be applied with a `gblur` effect. C and D will be affected, A and B will not be affected.
Then the new palette will be rendered to the main palette. Finally B will be rendered.

## Multiple Effects

Multiple effects could be used together. The order matters.

```elm
REGL.group [
    A,
    B,
    C
]
```

A effect will be applied before B, while B effect will be applied before C.

## Nested Effects

Nested effects are also supported.

```elm
REGL.group [ A ] [
    REGL.group [ B ] [
        C
    ]
]
```

Here C will be first applied with effect B, then applied with effect A.

## Built-in Effects

`Elm-REGL` provides several builtin effects in `REGL.Effects`, conventionally imported as `E`:

```elm
import REGL.Effects as E
```

### `blur`

```elm
blur : Float -> List Effect
blur radius =
    ...
```

Simple box-blur effect.

**Parameters:**

- `Float` — `radius`: blur radius in pixels (virtual units). Larger = more blur; `0` = no effect.

**Returns:** A list of effects (the blur may expand into multiple passes internally), pass it directly to `REGL.group`.

### `alphamult`

```elm
alphamult : Float -> Effect
alphamult a =
    ...
```

Multiply the alpha of every pixel in the group by `a`.

**Parameters:**

- `Float` — `a`: alpha multiplier. `0` = invisible; `1` = unchanged; values between give partial transparency; values `> 1` are clamped by the framebuffer.

:::warning
Using this effect to fade a single renderable is relatively slow because it forces a full render-to-texture pass. For solo texture rendering, prefer setting `alpha` directly on the render command (e.g., `rectTexture ... |> withAlpha 0.5` if such a helper exists, or use premultiplied colors).
:::

### `colormult`

```elm
colormult : Float -> Float -> Float -> Float -> Effect
colormult r g b a =
    ...
```

Multiply each color channel of every pixel by a separate factor.

**Parameters:**

- `r`, `g`, `b`, `a`: per-channel multipliers. Use `1.0` to pass through unchanged. Passing `< 1` darkens; `> 1` brightens (clamped to display range).

**Use cases:** tinting (e.g., red-wash for a damage effect), desaturation (multiply rgb by `0.5`), grayscale approximation (set all three rgb to the same value).

### `fxaa`

```elm
fxaa : Effect
fxaa =
    ...
```

Fast approximate anti-aliasing. Smooths out the jagged edges of shapes and text at low cost.

**Notes:** Best applied near the outermost group so it can see the fully composed scene. Takes no parameters.

### `gblur`

```elm
gblur : Float -> List Effect
gblur sigma =
    ...
```

Higher-quality two-pass Gaussian blur.

**Parameters:**

- `Float` — `sigma`: standard deviation of the Gaussian kernel. Roughly corresponds to "blur strength" in pixels. Typical values: `1`–`10`.

**Notes:** Much smoother than `blur` but slower — uses two render passes.

### `crt`

```elm
crt : Float -> Effect
crt count =
    ...
```

CRT-style scan-line effect with slight barrel distortion.

**Parameters:**

- `Float` — `count`: number of scan lines across the screen.

**Notes:** Must be applied as the outermost effect for correct results, because it samples the full framebuffer.

### `pixilation`

```elm
pixilation : Float -> Effect
pixilation ps =
    ...
```

Pixelate the group, snapping colors to `ps × ps` blocks.

**Parameters:**

- `Float` — `ps`: pixel size. `1` = no effect; `4` = every 4×4 real-pixel block is averaged into one "chunky pixel".

**Use case:** Retro stylization, "demake" overlays, mosaic censor.

:::tip
You could also write your custom effects using shaders. See [Custom Programs](./custom_programs.md).
:::
