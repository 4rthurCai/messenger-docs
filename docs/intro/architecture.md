---
sidebar_position: 4
---

# Runtime Architecture

This page is a box-by-box walkthrough of the Messenger runtime diagram (shown on the [Messenger Model](./model.md) page). Every labelled node in the diagram is documented here, in clockwise order starting from the input pipeline, with cross-links to the detailed API pages.

![](/img/intro1.jpg)

The diagram has two main zones — **User Code** (blue dashed) and **Core Code** (red dashed) — with a bridge labelled "GCLoad/GCUnload" that connects them.

## 1. User Code Zone

These are the things you write. The CLI template scaffolds them for you.

### Scene

The only object running at a time. Owns a `commonData` and a list of layers.

- **Type alias:** `MAbstractScene userdata scenemsg` (see `Messenger.Scene.Scene`).
- **Two flavors:** [Raw Scene](../helloworld/scene_layer.md#raw-scene) (bare `init`/`update`/`view`) or [Layered Scene](../helloworld/scene_layer.md#layered-scene) (auto-dispatches to layers).
- **Scene prototype:** reusable scene template parameterized by `idata`. See [Scene Prototype](../sproto/sproto.md).

### Layer

An ordered sub-unit of a scene that groups related logic and UI.

- **Type alias:** `AbstractLayer cdata userdata tar msg scenemsg` (see `Messenger.Layer.Layer`).
- **May or may not own components**: the `-c` CLI flag generates the component plumbing.
- **Layer-to-layer communication:** layers send `Other (target, msg)` messages to peers in the same scene; the scene's `updateObjects` engine delivers them via `updaterec`.
- Docs: [Scenes and Layers](../helloworld/scene_layer.md#layers), [Message Passing](../helloworld/mpass.md).

### Component

The smallest reusable unit in a layer. The yellow circles in the diagram.

- **Types:** [User Component](../component/user.md) (scene-specific), [Portable Component](../advanced/portable.md) (reusable across scenes), [Init-Update Component](../advanced/portable.md#init-update-component-messengercomponentinitupdatecomponent) (with a one-shot `initUpdate`).
- **Base data (`bdata`):** optional shared-type data across component instances of the same group. See [Basic Component Model](../component/basic.md).
- **Message flow:** component → component via `Other`; component → layer via `Parent`; component → core via `Parent <| SOMMsg`.

## 2. Input Pipeline (Left side of Core Code)

The path that turns browser events into `UserEvent` values your `update` functions receive.

### Elm Subscriptions

Low-level hookup to the Elm runtime. Messenger's `Messenger.UI.Subscription` module registers subscriptions for:

- `Browser.Events.onAnimationFrame` (ticks)
- `Browser.Events.onKeyDown` / `onKeyUp`
- `Browser.Events.onVisibilityChange`
- Mouse events (via ports in `elm-messenger.js` for pointer-lock-safe delivery)
- `reglupdate`, `recvREGLCmd`, `promptReceiver` ports

You never edit these directly — they come from the user config `ports` record and the core's subscription wiring.

### WorldEvent

Raw event type emitted by subscriptions. Includes events the user doesn't see directly.

```elm
type WorldEvent
    = WTick Float
    | WKeyDown Int
    | WKeyUp Int
    | NewWindowSize ( Float, Float )
    | WindowVisibility Visibility
    | SoundLoaded String (Result Audio.LoadError Audio.Source)
    | REGLRecv Encode.Value
    | WMouseDown Int ( Float, Float )
    | WMouseUp Int ( Float, Float )
    | MouseMove ( Float, Float )
    | WMouseWheel Int
    | WPrompt String String
    | NullEvent
```

**Why a separate type?** Not every world event is user-relevant. `NewWindowSize`, `SoundLoaded`, `REGLRecv`, and `MouseMove` are handled by the core and only update `globalData` / `internalData` — they never reach your `update`. Exposing them would force every user to handle noise cases.

### Filter (WorldEvent → UserEvent)

The core runs a filter (in `Messenger.UI.Update`) that:

1. Consumes internal-only world events (updating `internalData`, `globalData.mousePos`, `globalData.pressedKeys`, sprite/audio loading state).
2. Converts user-facing world events to the corresponding `UserEvent` and routes them to the current scene's `update`.
3. Drops `NullEvent`.

Dashed line in the diagram: certain `WorldEvent`s (resource-load completions, REGL command responses) feed directly into **Core Data** rather than producing a `UserEvent`.

### UserEvent

What your `update` functions actually see.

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

Full details per variant: [Events overview](../event/event.md), [Tick](../event/tick.md), [Keyboard](../event/keyboard.md), [Mouse](../event/mouse.md).

## 3. Update Dispatch (Center of Core Code)

The red `Update` box is the core's per-event dispatcher. It is built from six small modules under `Messenger.UI`:

| Module | Responsibility |
|---|---|
| `Messenger.UI.Init` | `init` — build the initial `Model`; load `allGlobalComponents`, kick off resource loads |
| `Messenger.UI.Subscription` | `subscriptions` — wire Elm subscriptions and ports into `WorldEvent`s |
| `Messenger.UI.Update` | `update` — per-event dispatcher (the red box) |
| `Messenger.UI.SOMHandler` | dispatch of `SceneOutputMsg`s produced by the scene/GCs |
| `Messenger.UI.View` | `view` — render the scene + GC post-processors via `ViewHandler` |
| `Messenger.UI` | `genMain` — assembles the five above into an Elm `Program` via `Audio.elementWithAudio` |

All of them are internal; you only ever touch `genMain`. The flow below documents what `Messenger.UI.Update.update` does on each `WorldEvent`.

### Per-event dispatch (what `update` does)

1. **Decode the world event** (via the `Filter` subsystem in §2). Non-user events are consumed here and update `Core Data` directly; user events become `UserEvent`.
2. **Timer advance (Tick only).** Call `Messenger.Model.updateSceneTime model delta` to advance `sceneStartTime`, `globalStartTime`, `sceneStartFrame`, `globalStartFrame` by `delta` (or `1` for the frame counters).
3. **Pressed-state bookkeeping.** On `KeyDown`/`KeyUp`/`WMouseDown`/`WMouseUp`/`MouseMove`, mutate `globalData.pressedKeys` / `pressedMouseButtons` / `mousePos` before invoking user code.
4. **Global Component update pass.** For each GC in `model.globalComponents`, call its `update` with the current `UserEvent` and the shared env. The GC's `baseData.dead` flag is checked afterwards — dead GCs are removed by `filterAliveGC`.
5. **Scene update pass.** Unroll the current scene and call its `update` with the GC-processed env. A layered scene internally recurses into its layers, then into components, collecting all `SceneOutputMsg`s up the tree.
6. **SOMHandler pass.** Every SOM emitted by GCs and the scene is piped through `Messenger.UI.SOMHandler` in emission order. The handler either:
   - Mutates `Model` / `GlobalData` (e.g., scene switch, volume change, GC load/unload).
   - Produces an Elm `Cmd` (audio port, alert, prompt, `sendInfo` for storage, `execREGLCmd` for renderer commands).
   - Kicks off an async resource load (bumps `totResNum`, registers the port callback).
7. **Cmds are batched** and returned to the Elm runtime, which executes them as [Side Effects](#side-effects). The new `Model` becomes the next frame's input.

### `Messenger.Model.Model`

```elm
type alias Model userdata scenemsg =
    { env : Env (MAbstractScene userdata scenemsg) userdata
    , globalComponents : List (AbstractGlobalComponent userdata scenemsg)
    }
```

The core's own model (not to be confused with user-defined "models"). Carries:

- **`env`** — the full environment. Its `commonData` field holds the **current running scene** (`MAbstractScene ...`). That's how GCs can manipulate the scene through `GCCommonData = MAbstractScene`.
- **`globalComponents`** — list of loaded GCs, updated before the scene each frame.

You don't build or inspect `Model` directly; it's passed around internally. The closest user-visible surface is the `Env` portion, handed to you as the first argument of every `update` and `view`.

### `Messenger.Model.updateSceneTime`

```elm
updateSceneTime : Model userdata scenemsg -> Float -> Model userdata scenemsg
```

Internal helper used in step 2 above. Advances both scene-scoped timers by `delta` (ms) and bumps the scene-frame counter. User code does not call this; if you need the elapsed time in an update, read `env.globalData.sceneStartTime` directly.

### `Messenger.Model.resetSceneStartTime`

```elm
resetSceneStartTime : Model userdata scenemsg -> Model userdata scenemsg
```

Zero out `sceneStartTime` and `sceneStartFrame`. Used by `Messenger.Scene.Loader.loadSceneByName` whenever `SOMChangeScene` is handled, so each new scene starts at time `0`. `globalStart*` is deliberately **not** touched.

### `Messenger.UI.genMain`

```elm
genMain : Input userdata scenemsg -> Output userdata scenemsg
```

User-facing entry point covered in [Scene API Reference](../helloworld/scene_layer.md#genmain). The template's `Main.elm` wires it up for you.

### GlobalData (input)

The red box labelled `GlobalData` on the left is the current state supplied to every `update` call via `Env`.

See [Getting Started](../helloworld/getstart.md) for every field.

## 4. Output Pipeline (Right side of Core Code)

Outputs from the scene are split into two channels: side-effect messages (`SceneOutputMsg`) and visual output (`Renderable`).

### SceneOutputMsg

User code's "system call" to the core.

- 13 variants covering scene changes, audio, alerts, prompt dialogs, volume, save, GC load/unload/call, FPS change, resource loading.
- Fully documented in [SOM Calls](../misc/som.md).

Each layer/component bubbles SOMs up as `Parent (SOMMsg ...)`. The scene forwards them to the core unchanged (or a `SceneResultRemap` GC may filter them — see below).

### SOMHandler

The **yellow** box at the bottom. It is the switch statement inside `Messenger.UI.SOMHandler` that maps each SOM to the concrete Elm effect:

| SOM | What SOMHandler does |
|---|---|
| `SOMChangeScene` | calls `loadSceneByName` (updates `globalData.currentScene`, resets `sceneStart*`) |
| `SOMPlayAudio` | adds to `audioRepo` (plays next tick via elm-audio) |
| `SOMStopAudio` / `SOMTransformAudio` | mutates `audioRepo` accordingly |
| `SOMSetVolume` | updates `globalData.volume` |
| `SOMAlert` / `SOMPrompt` | calls `ports.alert` / `ports.prompt` Cmd |
| `SOMSaveGlobalData` | encodes `UserViewGlobalData` and calls `ports.sendInfo` to write to `localStorage` |
| `SOMLoadGC` / `SOMUnloadGC` / `SOMCallGC` | mutates the global component list |
| `SOMChangeFPS` | sends a REGL command to adjust the render pacing |
| `SOMLoadResource` | kicks off an async resource load, bumping `totResNum` |

The handler's outputs feed **Side Effects** (through ports / elm-audio commands) and/or update `GlobalData` in place, which feeds back into the next `Update` cycle.

### Renderable

The pure value type produced by every `view` function. A declarative draw tree (`REGL.group` trees of shapes, textures, and effects). Only executes when the core passes it to `ViewHandler`.

See [Rendering](../rendering/render.md) and the API for [shapes](../rendering/shapes.md), [textures](../rendering/texture.md), [text](../rendering/text.md).

### ViewHandler

The yellow box labelled `ViewHandler`. It is the bridge from Elm-regl's declarative output to the actual WebGL side effect.

Steps each frame:

1. Take the scene's root `Renderable`.
2. Apply each active Global Component's `postProcessor` in load order.
3. Serialize the resulting DRDL tree.
4. Send the serialized tree to JS via the `execREGLCmd` port. JS invokes WebGL.

Implemented in `Messenger.UI.View`. You don't call it; just return `Renderable` values from `view`.

### Side Effects

The grey box in the bottom-right. This is everything that leaves the pure Elm world: WebGL draw calls, audio playback, `localStorage` writes, browser alert/prompt dialogs, port-based JS calls (e.g. custom REGL commands, CDN fetches).

Messenger collects every effect at one place (the return of `update`) so the core stays pure — you never call `Cmd` directly from user code. The SOM/port system is the only way to cause an effect.

## 5. Global Component Zone

The blue-dashed inner box in the core. Global components run **inside** the core but are **loaded by user code**.

### GC Lifecycle: GCLoad / GCUnload

The arrow labelled "GCLoad/GCUnload" in the diagram is the contract between User Code and Core Code for managing GCs.

- **At startup:** `GlobalComponents.elm` lists `allGlobalComponents`. The core loads each into its list before running any scene.
- **At runtime (load):** a scene/layer/component emits `Parent <| SOMMsg <| SOMLoadGC storage`. On the next frame, the core initializes the GC and appends it.
- **At runtime (unload):** emit `Parent <| SOMMsg <| SOMUnloadGC target`, or the GC can self-terminate by setting `baseData.dead = True`.
- **Message to GC:** emit `Parent <| SOMMsg <| SOMCallGC ( target, jsonValue )`. The core invokes the matching GC's `updaterec`.

See [Global Component](../advanced/gc.md) and [SOM calls](../misc/som.md#somloadgc-somunloadgc-somcallgc).

### GC Update

Same `update` function signature as a scene/layer/component. Runs **once per frame before the scene's update**. Receives `UserEvent` and the scene (via `GCCommonData = MAbstractScene`).

Use cases: frame pacing, global keybinds (pause, quit), debug overlays, performance measurement (FPS GC).

### SceneResultRemap

A **hook for GCs to intercept the scene's update result**. After the scene runs, each GC gets a chance to rewrite the list of emitted SOMs and the updated `env`.

Implemented via `Messenger.Scene.Scene.updateResultRemap`:

```elm
updateResultRemap
    : ( ( List (SceneOutputMsg ...), env )
      -> ( List (SceneOutputMsg ...), env )
      )
    -> AbstractScene ...
    -> AbstractScene ...
```

A GC uses this (from its own `update`) to replace the running scene with a remapped version. The canonical example is the **Transition GC**, which filters out `SOMChangeScene` / `SOMLoadGC` from the outgoing scene so transitions don't get preempted:

```elm
-- Snippet from messenger-extra/Transition/Model.elm
let
    newScene =
        updateResultRemap remap env.commonData
in
( { env | commonData = newScene }, ... )
```

Because GCs update before the scene, the remap they install is in effect for the scene's very next update.

### PostProcessor

The per-GC `baseData.postProcessor : Renderable -> Renderable`.

After the scene and all GCs produce their `Renderable`, ViewHandler folds every loaded GC's `postProcessor` over the root renderable (in load order). This lets GCs add effects that wrap the entire output — transitions (dissolve), loading screens (darken), CRT filters, pause overlays, etc.

Default is `identity`. Set it via `{ bdata | postProcessor = \r -> myEffect r }` inside your GC's `update`.

See the Transition GC source for a real-world usage.

## 6. Core Data

The orange `Core Data` node receives dashed-arrow updates from `WorldEvent` and `SOMHandler`.

This is `globalData.internalData` — the private, non-user-facing state:

```elm
type alias InternalData =
    { browserViewPort : ( Float, Float )
    , realWidth : Float
    , realHeight : Float
    , startLeft : Float
    , startTop : Float
    , sprites : Dict String REGL.Texture
    , loadedResNum : Int
    , totResNum : Int
    , fonts : Set String
    , programs : Set String
    , virtualWidth : Float
    , virtualHeight : Float
    , audioRepo : AudioRepo
    }
```

**What's in it:**

- `browserViewPort`, `realWidth`, `realHeight`, `startLeft`, `startTop`, `virtualWidth`, `virtualHeight` — resolved from `NewWindowSize` world events and the virtual canvas configuration. Used for coordinate conversions.
- `sprites`, `fonts`, `programs` — populated as resources finish loading (either from `allTexture`/`allFont`/`allProgram` at startup or via `SOMLoadResource`).
- `loadedResNum`, `totResNum` — resource-load progress. Compare to detect when all assets are ready (see [Asset Loading](../advanced/assetload.md)).
- `audioRepo` — currently playing audio streams, with their channel/name/duration.

**Where it comes from:**

- `WorldEvent`s like `NewWindowSize`, `SoundLoaded`, `REGLRecv` update it directly (dashed arrows in the diagram).
- `SOMHandler` updates it when it processes `SOMPlayAudio`, `SOMStopAudio`, `SOMLoadResource` (arrow labelled SOMHandler → Core Data).

**How to use it:**

- Read-only for user code via `env.globalData.internalData`.
- Passed to coordinate helpers (`posToReal`, `lengthToReal`, etc.) and render helpers (`renderSprite`, `textureDim`, `audioDuration`).
