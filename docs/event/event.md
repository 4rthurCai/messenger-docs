---
sidebar_position: 1
---

# Events

There are two types of events in Messenger: _World Event_ and _User Event_. World event is the event Messenger can access while user event is the event users actually receive and it is a subset of the world event as some world event will not send to user.

:::tip Architecture
See [Runtime Architecture § Input Pipeline](../intro/architecture.md#2-input-pipeline-left-side-of-core-code) for how `WorldEvent` flows from Elm Subscriptions, through the Filter, into `UserEvent` for your `update` functions.
:::

```elm
type UserEvent
    = Tick Float
    | KeyDown Int
    | KeyUp Int
    | MouseDown Int ( Float, Float )
    | MouseUp Int ( Float, Float )
    | MouseWheel Int
    | Prompt String String
```

**Variants:**

- **`Tick delta`** — animation tick, fires on every frame. `delta` is milliseconds since the last tick. See [Tick Event](./tick.md).
- **`KeyDown keyCode`** / **`KeyUp keyCode`** — keyboard press/release. See [Keyboard Event](./keyboard.md).
- **`MouseDown button (x, y)`** / **`MouseUp button (x, y)`** — mouse button press/release with virtual-canvas coordinates. See [Mouse Event](./mouse.md).
- **`MouseWheel delta`** — scroll wheel / touchpad scroll. Positive `delta` = scrolling down.
- **`Prompt name result`** — user response from a `SOMPrompt` dialog. `name` identifies which prompt (see [SOMPrompt](../misc/som.md#somprompt)); `result` is the string the user entered (empty on cancel).

## Update Signature and Block Indicator

Every general model (layer, component) will use `UserEvent` when updating. Recall the `update` function:

```elm
update : env -> event -> data -> bdata -> ( ( data, bdata ), List (Msg tar msg sommsg), ( env, Bool ) )
```

**Return values:**

1. **`( data, bdata )`**: the updated object state (for layers, `bdata` is always `()`).
2. **`List (Msg tar msg sommsg)`**: messages to emit — `Other (target, msg)` to peers in the same group, or `Parent (MsgBase msg sommsg)` to bubble up (for `SOMMsg` or `OtherMsg` to the parent).
3. **`( env, Bool )`**: the possibly-mutated environment (you can, e.g., update the camera via `setCameraPos`), and the **block indicator**.

The last `Bool` is a **block** indicator. Every general model is able to block event from sending to the next general components when updating.

**Effect:** returning `True` in the block flag stops the event from being delivered to any *later* object in the enclosing list (in update order). Typical use: a foreground UI layer handling a mouse click and blocking world-space layers behind it from also receiving it.

:::note
The order of updating layers in a scene is opposite to the order of rendering layers in a scene. This mechanism is designed to enable layers to block messages from passing to the layers behind it. This is useful when you are handling mouse events. When a layer handles a mouse click event, you don't want other layers to also be triggered.
:::

Take an example, there are two layers in the scene in the order of `[A, B]` when initializing the scene. This means that A is rendered before B but A will be updated after B. Suppose the `update` of A emits `[A1, A2]` `SOMMsg`s and B emits `[B1, B2]` `SOMMsgs`, then the core will handle `SOMMsg` in the order of B1, B2, A1, A2.
