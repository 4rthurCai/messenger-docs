---
sidebar_position: 9
---

# Compositors

As seen before, an effect could be only applied to one renderable. What if I want to render something using multiple renderables?

The simplest example is `dstOverSrc`:

```elm
{-| Draw the dst renderable over the src renderable.
-}
dstOverSrc : Renderable -> Renderable -> Renderable
dstOverSrc src dst =
```

This is the default behavior when you list renderables in `REGL.group`. For example, `REGL.group [] [A, B, C]` is the same as `dstOverSrc (dstOverSrc A B) C`.

Commands like `dstOverSrc` are called compositors. They accept multiple renderables as inputs and output a renderable.

Compositors may also be nested.

## Built-in Compositors

All live in `REGL.Compositors`. Conventionally imported as `Comp`:

```elm
import REGL.Compositors as Comp
```

### `dstOverSrc`

```elm
dstOverSrc : Renderable -> Renderable -> Renderable
dstOverSrc src dst =
    ...
```

Draw `dst` on top of `src` using standard alpha blending. This is the default behavior of `REGL.group [] [a, b]`, so you rarely call it directly — use it only when you want an explicit 2-argument form (e.g., inside a pipeline).

**Parameters:**

- `src`: the background renderable.
- `dst`: the foreground renderable drawn over `src`.

### `maskBySrc`

```elm
maskBySrc : Renderable -> Renderable -> Renderable
maskBySrc src dst =
    ...
```

Keep the pixels of `dst` only where `src` has non-zero alpha; elsewhere `dst` is clipped to fully transparent. Think of `src` as a stencil cutout.

**Parameters:**

- `src`: the mask (its alpha channel controls visibility).
- `dst`: the renderable being masked.

**Example — spotlight effect:**

```elm
Comp.maskBySrc
    (P.circle env.globalData.mousePos 100 Color.white)    -- mask: a disc at mouse
    (viewScene env data)                                   -- only this disc is visible
```

### `imgFade`

```elm
imgFade : String -> Float -> Bool -> Renderable -> Renderable -> Renderable
imgFade mask t invert src dst =
    ...
```

Blend `src` and `dst` using a grayscale mask image as the dissolve pattern. As `t` advances, progressively more pixels switch from `src` to `dst` based on the mask's luminance.

**Parameters:**

- `String` — `mask`: name of a texture registered in `allTexture`. Should be a grayscale gradient; a [reference image is here](https://github.com/elm-messenger/elm-regl/blob/main/docs/asset/mask.jpg).
- `Float` — `t`: progress `0..1`. At `0`, fully `src`; at `1`, fully `dst`.
- `Bool` — `invert`: if `True`, flip the mask (dark pixels transition first instead of light).
- `src`, `dst`: the two renderables.

**Use case:** Scene transitions with custom dissolve patterns (circular wipe, diamond wipe, Star-Wars-style swipe). Underpins `fadeOutImg` / `fadeInImg` / `fadeImgMix` in the Transition GC.

### `linearFade`

```elm
linearFade : Float -> Renderable -> Renderable -> Renderable
linearFade t src dst =
    ...
```

Linear crossfade between `src` and `dst`.

**Parameters:**

- `Float` — `t`: progress `0..1`. At `0`, fully `src`; at `1`, fully `dst`; in between, both are drawn at opacities `(1 - t)` and `t` respectively.
- `src`, `dst`: the two renderables.

**Use case:** Underpins `fadeMix` and the color/renderable fade effects in the Transition GC. Also useful for crossfading two images without a full scene transition (e.g., day/night cycle).
