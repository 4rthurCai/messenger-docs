---
sidebar_position: 2
---

# Coordinate and Camera System

By default Messenger integrates Elm-regl's camera and virtual coordinate system.

The default virtual canvas size is `1920x1080`.

The following is an illustration of the coordinate system:

![](/img/coordinate.png)

The coordinate increases on the east and south direction.

Note that this is only virtual coordinates used in Messenger, and the actual canvas size may vary based on screen size.

## Camera System

Messenger provides with a Global Camera that could be set in `globalData.camera` and many Local Cameras that could override the global camera's rule.

A camera setting is defined as:

```elm

{-| Camera settings.
-}
type alias Camera =
    { x : Float
    , y : Float
    , zoom : Float
    , rotation : Float
    }
```

The `x` and `y` are the center coordinates of the camera. The camera will capture a canvas in the virtual coordinate system of size specified in virtual canvas size.

By default, `x` and `y` are set to half of the virtual canvas size, which in our case is `960` and `540`.
`zoom` is 1 and `rotation` is 0 by default. The default camera is also called UI camera as it is mainly used for UI drawing.

A great feature of Messenger's camera system is that the global camera setting could be **override** by using `groupWithCamera`.

```elm
groupWithCamera : Camera -> List Effect -> List Renderable -> Renderable
```

You may even override the camera inside a `groupWithCamera`:

```elm
groupWithCamera camera1 [
    groupWithCamera camera2 [
        ...
    ]
]
```

You could use the default camera (UI camera) by calling `defaultCamera` from `Messenger.Coordinate.Camera`.

## Manual Coordinate System Transformation

In some cases, users may want to manually transform a coordinate in world space to view space, or vice versa. Messenger provides two handy functions in `Messenger.Coordinate.Camera`:

```elm
{-| Tranform a position from the world coordinate system to the view (camera) coordinate system.
-}
worldToView : Camera -> ( Float, Float ) -> ( Float, Float )
worldToView camera ( x, y ) =

{-| Transform a position from the view coordinate system to the world coordinate system.

This is the inverse of `worldToView`.

-}
viewToWorld : Camera -> ( Float, Float ) -> ( Float, Float )
viewToWorld camera ( x, y ) =
```

## Coordinate & Camera API Reference

All functions below are in `Messenger.Coordinate.Coordinates` or `Messenger.Coordinate.Camera`. You rarely need most of them — Messenger handles coordinate conversions internally — but they're useful for hit-testing, custom rendering, or placing HTML overlays.

### Virtual ↔ Real Coordinates

#### `posToReal`

```elm
posToReal : InternalData -> ( Float, Float ) -> ( Float, Float )
```

Convert a virtual-canvas coordinate to a real-pixel coordinate **inside the rendered canvas** (origin = top-left of the canvas element, not of the screen).

**Parameters:**
- `InternalData`: pass `env.globalData.internalData`
- `(Float, Float)`: a virtual-coordinate point

**Example:** With a virtual canvas of `1920×1080` rendered in a real canvas of `960×540`, the virtual point `(1200, 600)` maps to the real pixel `(600, 300)`.

#### `posToVirtual`

```elm
posToVirtual : InternalData -> ( Float, Float ) -> ( Float, Float )
```

Inverse of `posToReal`. Convert real canvas pixels to virtual coordinates.

#### `fixedPosToReal`

```elm
fixedPosToReal : InternalData -> ( Float, Float ) -> ( Float, Float )
```

Like `posToReal`, but **adds the canvas element's position on the page** (`startLeft`, `startTop` from `InternalData`). Returns screen-wide pixel coordinates.

**When to use:** Positioning HTML overlays via `extraHTML` — they need browser-wide absolute coordinates, not canvas-relative ones.

#### `fromMouseToVirtual`

```elm
fromMouseToVirtual : InternalData -> ( Float, Float ) -> ( Float, Float )
```

Convert a raw browser mouse position (screen pixels) into a virtual-canvas coordinate. Messenger already does this for you — mouse events delivered to `update` are already in virtual coordinates via `globalData.mousePos`. Only use this if you're reading raw events some other way.

#### `lengthToReal` / `fromRealLength`

```elm
lengthToReal : InternalData -> Float -> Float
fromRealLength : InternalData -> Float -> Float
```

Convert a single length (not a point) between virtual and real units. The scaling ratio is computed from the **width** axis. Useful for sizing things when aspect ratios don't match.

### Hit-Testing

#### `judgeMouseRect`

```elm
judgeMouseRect : ( Float, Float ) -> ( Float, Float ) -> ( Float, Float ) -> Bool
```

Test whether a mouse position lies inside an axis-aligned rectangle.

**Parameters:**
- mouse position `(mx, my)`
- rectangle top-left `(x, y)`
- rectangle size `(w, h)`

**Example:**

```elm
if judgeMouseRect env.globalData.mousePos ( 100, 100 ) ( 200, 50 ) then
    -- mouse is over the 200×50 button at (100,100)
    ...
```

#### `judgeMouseCircle`

```elm
judgeMouseCircle : ( Float, Float ) -> ( Float, Float ) -> Float -> Bool
```

Same, but for a circle defined by center and radius.

#### `judgeMouseRectWithCamera`

```elm
judgeMouseRectWithCamera : InternalData -> Camera -> ( Float, Float ) -> ( Float, Float ) -> ( Float, Float ) -> Bool
```

Test hit for a rectangle that's drawn in a non-UI camera (e.g., a world-space camera with zoom/rotation). The function converts the mouse position from the default UI camera into the target camera's world space before testing.

**Parameters:** `InternalData`, the target `Camera`, then mouse position, rect top-left, and rect size.

### Camera Setters (`Messenger.Coordinate.Camera`)

These return a new `GlobalData` with the camera updated. They only affect the **global** camera — local cameras must be built manually and passed to `groupWithCamera`.

#### `setCameraPos`

```elm
setCameraPos : ( Float, Float ) -> GlobalData u -> GlobalData u
```

Set the camera center position `(x, y)`.

#### `setCameraScale`

```elm
setCameraScale : Float -> GlobalData u -> GlobalData u
```

Set the camera zoom. `1.0` is no zoom; `2.0` is 2× zoomed in (things look twice as large); `0.5` zooms out.

#### `setCameraAngle`

```elm
setCameraAngle : Float -> GlobalData u -> GlobalData u
```

Set the camera rotation in **radians**. Positive values rotate counterclockwise.

**Example — shake effect:**

```elm
update env _ data =
    let
        shakeX = sin (env.globalData.currentTimeStamp * 0.05) * 5
        newGD = setCameraPos ( 960 + shakeX, 540 ) env.globalData
    in
    ( data, [], ( { env | globalData = newGD }, False ) )
```

#### `defaultCamera`

```elm
defaultCamera : GlobalData u -> Camera
```

Return a fresh UI camera centered on the virtual canvas with no zoom or rotation. Useful as a reset or as an argument to `groupWithCamera` when you want to switch back to the UI camera mid-render.

#### `worldToView` / `viewToWorld`

```elm
worldToView : Camera -> ( Float, Float ) -> ( Float, Float )
viewToWorld : Camera -> ( Float, Float ) -> ( Float, Float )
```

Transform a point through the camera's affine transform (translate + rotate + scale). `worldToView` maps world space → screen-aligned view space; `viewToWorld` is the inverse. Used internally by `judgeMouseRectWithCamera`.

### HTML Overlay Helper (`Messenger.Coordinate.HTML`)

#### `genAttribute`

```elm
genAttribute : InternalData
            -> ( Float, Float )  -- virtual top-left
            -> ( Float, Float )  -- virtual size (w, h)
            -> List (Html.Attribute msg)
```

Produce the CSS `style` attributes needed to position an HTML element over the canvas at a virtual-coordinate rectangle.

**Returns:** A list containing `position: fixed`, `left`, `top`, `width`, `height` — all already converted from virtual to real pixels and offset by the canvas's screen position.

**When to use:** With `globalData.extraHTML`, when you want real HTML (text input, `<video>`, iframes) aligned to a rectangle in your virtual canvas. The coordinates track canvas resize automatically.

**Example:**

```elm
import Html
import Messenger.Coordinate.HTML exposing (genAttribute)

let
    attrs = genAttribute env.globalData.internalData ( 400, 300 ) ( 500, 100 )
in
Html.input (Html.Attributes.placeholder "type here" :: attrs) []
```
