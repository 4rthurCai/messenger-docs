---
sidebar_position: 5
---

# Shapes

Elm REGL provides several builtin commands to draw shapes. All those commands are in `REGL.BuiltinPrograms`. Positions and sizes are always in **virtual coordinates**; Messenger handles the virtual→real conversion during rendering.

## Triangle

```elm
triangle : ( Float, Float ) -> ( Float, Float ) -> ( Float, Float ) -> Color -> Renderable
triangle p1 p2 p3 color =
    ...
```

Draw a filled triangle through three points.

**Parameters:**

- `p1`, `p2`, `p3`: three vertex coordinates.
- `Color`: fill color (remember the premultiplied-alpha rule — see [Color](./color.md)).

**Example:**

```elm
P.triangle ( 100, 100 ) ( 200, 100 ) ( 150, 50 ) Color.red
```

## Rectangle

### `quad` (Not Recommended)

```elm
quad : ( Float, Float ) -> ( Float, Float ) -> ( Float, Float ) -> ( Float, Float ) -> Color -> Renderable
```

Draw an arbitrary quadrilateral through four points in order. Slower than `rect` because the GPU has to set up a non-axis-aligned primitive. Prefer `rect` / `rectCentered` whenever the quad is rectangular.

### `rect`

```elm
rect : ( Float, Float ) -> ( Float, Float ) -> Color -> Renderable
rect ( x, y ) ( w, h ) color =
    ...
```

Draw an axis-aligned rectangle with its top-left at `(x, y)` and size `(w, h)`. Internally forwards to `rectCentered` after converting to center-size form.

### `rectCentered` (Recommended)

```elm
rectCentered : ( Float, Float ) -> ( Float, Float ) -> Float -> Color -> Renderable
rectCentered ( cx, cy ) ( w, h ) angle color =
    ...
```

Draw a rectangle centered at `(cx, cy)` with size `(w, h)` rotated by `angle` radians.

**Why recommended:**

- Directly maps to one GPU primitive (no wrapping transform).
- Supports rotation natively without needing a separate transform call.

**Example — spinning square:**

```elm
P.rectCentered ( 960, 540 ) ( 200, 200 ) (env.globalData.globalStartTime * 0.001) Color.blue
```

## Polygon

### `poly`

```elm
poly : List ( Float, Float ) -> Color -> Renderable
poly points color =
    ...
```

Fill a polygon from a list of vertex coordinates. Internally uses the `triangles` [OpenGL primitive](https://www.khronos.org/opengl/wiki/primitive) with triangle-fan-like tessellation — best for convex polygons.

**Notes:**

- For concave polygons or complex shapes, you may need to pre-triangulate and use `polyPrim`.
- At least three points are required.

### `polyPrim`

```elm
polyPrim : List ( Float, Float ) -> Color -> Primitive -> Renderable
```

Same as `poly`, but lets you pick the [OpenGL primitive type](https://www.khronos.org/opengl/wiki/primitive) (`Triangles`, `TriangleStrip`, `TriangleFan`). Useful when you've pre-arranged points for a specific tessellation strategy.

## Lines

### `lines`

```elm
lines : List ( ( Float, Float ), ( Float, Float ) ) -> Color -> Renderable
lines segments color =
    ...
```

Draw independent line segments. Each tuple is a `(start, end)` pair.

**Example:**

```elm
P.lines
    [ ( ( 0, 0 ), ( 100, 100 ) )
    , ( ( 100, 100 ), ( 200, 50 ) )
    ]
    Color.black
```

### `linestrip` / `lineloop`

Use these when the input is a **path** of consecutive points (not pre-paired segments):

```elm
linestrip : List ( Float, Float ) -> Color -> Renderable
lineloop : List ( Float, Float ) -> Color -> Renderable
```

- **`linestrip`** draws `n-1` segments through `n` consecutive points (an open polyline).
- **`lineloop`** is like `linestrip` but also closes back to the first point (an outlined polygon).

## Curves

Elm REGL has no builtin curve primitives; sample the curve and feed points to `linestrip` or `poly`.

A helper named `functionCurve` in the library takes a numeric function `Float -> (Float, Float)`, samples it at a given rate, and produces the point list. See its source for exact arguments.

## Circle

```elm
circle : ( Float, Float ) -> Float -> Color -> Renderable
circle ( cx, cy ) radius color =
    ...
```

Draw a filled circle centered at `(cx, cy)` with the given `radius`.

**Notes:**

- Uses signed-distance shading — anti-aliased by default, with no polygon count to tune.
- For hollow circles, combine with a larger `circle` of the background color, or use a shader-based ring primitive.

**Example:**

```elm
P.circle ( 960, 540 ) 150 Color.white
```
