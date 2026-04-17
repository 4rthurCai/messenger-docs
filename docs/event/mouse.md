---
sidebar_position: 3
---

# Mouse Event

## `MouseDown`

**Definition:** `MouseDown Int ( Float, Float )`

Triggered when a mouse button is pressed.

**Parameters:**

- `Int` — `button`: which mouse button. Constants in `Messenger.Misc.KeyCode`:
  - `mouseLeftButton` = `0`
  - `mouseMidButton` = `1`
  - `mouseRightButton` = `2`
  - Additional values (4, 5 = back/forward buttons) follow the [MDN `MouseEvent.button`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/button) spec.
- `( Float, Float )` — `position`: the mouse position at the moment of press, in **virtual canvas coordinates**. Messenger has already converted from raw screen pixels for you.

**Example:**

```elm
update env evt data =
    case evt of
        MouseDown 0 ( x, y ) ->
            if judgeMouseRect ( x, y ) ( 100, 100 ) ( 200, 50 ) then
                -- left-click landed inside the button
                ( { data | clicked = True }, [], ( env, True ) )

            else
                ( data, [], ( env, False ) )

        _ ->
            ( data, [], ( env, False ) )
```

## `MouseUp`

**Definition:** `MouseUp Int ( Float, Float )`

Triggered when a mouse button is released. Same parameters as `MouseDown`.

**Semantics:**

- Fires even if the mouse cursor has moved outside the canvas between `MouseDown` and `MouseUp`.
- Use `MouseUp` (not `MouseDown`) for "button clicked" UI behavior — this matches standard desktop UX where cancelling a click is done by dragging off the button before release.

:::tip
Current position of the mouse could also be got from `globalData.mousePos`, which is updated continuously on every mouse-move (no explicit event needed).
:::

## `MouseWheel`

**Definition:** `MouseWheel Int`

Triggered by mouse wheel or touchpad scroll.

**Parameters:**

- `Int` — `delta`: vertical scroll amount. Corresponds to the [`deltaY`](https://developer.mozilla.org/en-US/docs/Web/API/WheelEvent/deltaY) of the underlying [WheelEvent](https://developer.mozilla.org/en-US/docs/Web/API/WheelEvent). Positive = scrolling **down**; negative = scrolling **up**.

**Example — zoom the camera with the wheel:**

```elm
MouseWheel d ->
    let
        currentZoom = env.globalData.camera.zoom
        newZoom = clamp 0.1 5 (currentZoom * (1 - toFloat d * 0.001))
        newGD = setCameraScale newZoom env.globalData
    in
    ( data, [], ( { env | globalData = newGD }, False ) )
```

:::note
Hit-testing helpers in `Messenger.Coordinate.Coordinates`:

- `judgeMouseRect pos rectPos rectSize` — check whether the mouse is in an axis-aligned rectangle.
- `judgeMouseCircle pos center radius` — check whether the mouse is in a circle.
- `judgeMouseRectWithCamera internalData camera pos rectPos rectSize` — same as `judgeMouseRect`, but the rectangle is defined in a non-UI camera's space (for hit-testing world-space objects).

The mouse coordinate from `globalData.mousePos` and mouse events is in the **default UI camera** (from `(0, 0)` to `(virtWidth, virtHeight)`). Use `judgeMouseRectWithCamera` when testing against geometry drawn with a custom camera (e.g., a scrolling world).

You can always write your own `judge` function for non-rectangular shapes.
:::

:::note
Users can use `globalData.pressedMouseButtons : Set Int` to check which mouse buttons are currently pressed, similar to `pressedKeys`.
:::
