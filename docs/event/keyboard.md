---
sidebar_position: 2
---

# Keyboard Event

## `KeyDown`

**Definition:** `KeyDown Int`

Triggered when a key is pressed.

**Parameters:**

- `Int`: The [keyCode](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/keyCode) of the pressed key.

**Semantics:**

- Fires **once** per physical press. Browser auto-repeat may emit additional `KeyDown` events if the user holds the key — if you only want to trigger once per press, track the previous state or use `globalData.pressedKeys`.

**Example:**

```elm
import Messenger.Misc.KeyCode as KC

update env evt data =
    case evt of
        KeyDown code ->
            if code == KC.space then
                ( { data | jumped = True }, [], ( env, False ) )

            else
                ( data, [], ( env, False ) )

        _ ->
            ( data, [], ( env, False ) )
```

## `KeyUp`

**Definition:** `KeyUp Int`

Triggered when a key is released.

**Semantics:**

- Fires exactly once per release, regardless of how long the key was held.
- By the time this fires, the key has been removed from `globalData.pressedKeys`.

---

Both events share the same `Int` parameter, which represents the [keyCode](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/keyCode) property of the keyboard event. The `keyCode` values of common keys are provided in `Messenger.Misc.KeyCode` (available in `messenger-extra`):

| Constant | Value | Key |
|---|---|---|
| `arrowUp` | 38 | ↑ |
| `arrowDown` | 40 | ↓ |
| `arrowLeft` | 37 | ← |
| `arrowRight` | 39 | → |
| `space` | 32 | Space |
| `escape` | 27 | Esc |
| `enter` | 13 | Enter |
| `backspace` | 8 | Backspace |
| `tab` | 9 | Tab |
| `shift` | 16 | Shift |
| `ctrl` | 17 | Ctrl |
| `alt` | 18 | Alt |
| `capsLock` | 20 | CapsLock |

For the full list of key codes, check all the keycodes [here](https://www.toptal.com/developers/keycode).

:::note
Users can use `globalData.pressedKeys : Set Int` to check at any time which keys are currently held, without having to track `KeyDown`/`KeyUp` yourself. This is ideal for continuous inputs like movement:

```elm
import Set
import Messenger.Misc.KeyCode as KC

-- In a Tick branch:
let
    isLeft = Set.member KC.arrowLeft env.globalData.pressedKeys
    isRight = Set.member KC.arrowRight env.globalData.pressedKeys
    dx = (if isRight then 1 else 0) - (if isLeft then 1 else 0)
in
...
```
:::
