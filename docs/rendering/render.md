---
sidebar_position: 1
---

# Rendering

:::tip Architecture
Rendering is the **right side of the Core Code zone** in the [Runtime Architecture diagram](../intro/architecture.md#4-output-pipeline-right-side-of-core-code). Each `view` returns a pure `Renderable`; the core's `ViewHandler` folds in every Global Component's `postProcessor` and then emits the WebGL side effect.
:::

As mentioned before, Messenger uses _virtual coordinates_ to render. The transformation from virtual coordinates to real coordinates are mostly done in the shaders.
The virtual coordinate system is supported by elm-regl, which makes the rendering process simpler for Messenger.

It also has a simple camera system that is able to transform, rotate and zoom the objects.
Users could also implement their own camera if needed.

The drawing style of Messenger is rather _declarative_. Declarative rendering has many benefits:

- Simple to read, debug and understand
- Allow transparent abstraction of layers

A famous example of declarative drawing API is SVG. However, SVG is only for vector graphics and it performs bad.

Messenger's rendering backend, elm-regl, uses a custom declarative language called **DRDL** (Declarative REGL Drawing Language). The elm-regl library generates DRDL from the elm side and passes it to elm REGL JS port.
The elm REGL JS will handle it and renders.

Users do not need to touch the low-level DRDL. Instead, elm-regl library provides the abstraction.

## Basic concepts

Elm-regl defines a basic type `Renderable`. Renderable is an abstraction of some drawings on the screen.

A REGL command is a function that generates a renderable.

For example, the command to draw a triangle is defined as:

```elm title="REGL/BuiltinPrograms.elm"
triangle : ( Float, Float ) -> ( Float, Float ) -> ( Float, Float ) -> Color -> Renderable
```

The commands like `triangle` does not really draw a triangle when you call it. The command internally genrates a call to a registerd REGL program. The call will be triggered to run the associated program during rendering after the update logic.

Users need to provide three coordinates and a color to draw a triangle. Remember that the `view` function of Messenger general model accepts a renderable, so it is very easy to draw anything in Messenger.

## Structural Drawing

The most important feature of declarative drawing is _structural drawing_. It allows users to group a list of renderables:

```elm title="REGL.Common"
group : List Effect -> List Renderable -> Renderable
```

**Parameters:**

- `List Effect`: effects applied to the composed group (e.g., `[ E.blur 5 ]`, `[ E.fxaa ]`). Pass `[]` for no effects. See [Effects](effects).
- `List Renderable`: children drawn in order. First element is at the bottom (drawn first), last is on top.

`group [] [a, b]` draws `a` first, then draws `b`. Elm REGL does not enable depth test so the order of rendering determines which is on the top.

Structural drawing allows users to divide a big scene into several "layers" and render them in different groups.

### `groupWithCamera`

```elm
groupWithCamera : Camera -> List Effect -> List Renderable -> Renderable
```

Same as `group`, but draws the contents through a specific `Camera` (override of the global camera). Used when part of the scene needs a different viewpoint — e.g., a scrolling world rendered with a world camera while UI stays in the default UI camera.

**Parameters:**

- `Camera`: a `{ x, y, zoom, rotation }` record. Use `defaultCamera gd` for the UI camera or build your own.
- `List Effect`, `List Renderable`: as above.

**Nested cameras:** cameras can be nested — the innermost `groupWithCamera` wins inside that block. See [Coordinate and Camera System](coordinates.md#camera-system).

### `P.empty`

```elm
P.empty : Renderable
```

A renderable that draws nothing. Return this from a `view` that should be visually empty — don't use `REGL.group [] []`, which still allocates a framebuffer pass.

:::tip
To render nothing, please use `P.empty` (from `REGL.BuiltinPrograms`) instead of `REGL.group [] []`.
:::
