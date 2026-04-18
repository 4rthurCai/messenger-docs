---
sidebar_position: 7
---

# Extra Library Utilities

The [`messenger-extra`](https://github.com/elm-messenger/messenger-extra) package provides features on top of `messenger-core`. It is an **optional** dependency — add it to your `elm.json` only if you need anything documented on this page.

```json
"dependencies": {
    "direct": {
        "linsyking/messenger-extra": "5.1.1",
        ...
    }
}
```

Current version covered here: **5.1.1** (compatible with core `17.x`).

The package is split into three exposed groups:

| Group | Modules |
|---|---|
| **Core Extension** | `Messenger.Layer.LayerExtra`, `Messenger.Component.PortableComponent`, `Messenger.Component.InitUpdateComponent` |
| **Misc** | `Messenger.Misc.KeyCode`, `Messenger.Misc.RNG`, `Messenger.Scene.VSR` |
| **GlobalComponents** | `Messenger.GlobalComponents.FPS.Model`, `Messenger.GlobalComponents.AssetLoading.Model`, `Messenger.GlobalComponents.Transition.Model`, `Messenger.GlobalComponents.Transition.Base`, `Messenger.GlobalComponents.Transition.Transitions` |

Every function/type exposed by the package is documented below.

---

## Core Extension

### `Messenger.Layer.LayerExtra`

Type sugar for the "five-step update" pattern layers typically use to manage components. Used by the Messenger CLI template and the [Advanced Component Management](./comp.md#five-step-updating-to-manage-components) guide.

#### `BasicUpdater`

```elm
type alias BasicUpdater data cdata userdata tar msg scenemsg =
    Env cdata userdata
    -> UserEvent
    -> data
    -> ( data, List (MMsg tar msg scenemsg userdata), ( Env cdata userdata, Bool ) )
```

A function with the same shape as a layer's `update`. Used as the first step to update the layer's own basic data (remove dead components, advance timers, etc.) before dispatching to child components.

**Example:**

```elm
updateBasic : BasicUpdater Data SceneCommonData UserData Target LayerMsg SceneMsg
updateBasic env evt data =
    ( { data | components = List.filter alive data.components }
    , []
    , ( env, False )
    )
```

#### `Distributor`

```elm
type alias Distributor data cdata userdata tar msg scenemsg cmsgpacker =
    Env cdata userdata
    -> UserEvent
    -> data
    -> ( data, ( List (MMsg tar msg scenemsg userdata), cmsgpacker ), Env cdata userdata )
```

A function that inspects the layer's state and **distributes targeted messages** to component groups. Runs in step 3 of the five-step pipeline (collision detection, AI decisions, etc.).

- `cmsgpacker` is a user-defined record: one `List (ComponentTarget, ComponentMsg)` per component group. Typically:
  ```elm
  type alias ComponentMsgPacker =
      { acomponents : List ( ComponentTarget, ComponentMsg )
      , bcomponents : List ( ComponentTarget, ComponentMsg )
      }
  ```
- Return value:
  1. Updated layer `data`.
  2. A pair of (layer-level messages to emit upstream, the `cmsgpacker` to forward to step 4).
  3. Updated `Env`.

See [Advanced Component Management](./comp.md#five-step-updating-to-manage-components) for a complete walkthrough.

---

### `Messenger.Component.PortableComponent`

Turn a scene-independent component (a "library component") into a concrete user component by providing codecs that translate between the library's target/message types and the scene's general types.

See the dedicated [Portable Components](./portable.md) page for tutorials and trade-offs. Below is the full API.

#### `ConcretePortableComponent`

```elm
type alias ConcretePortableComponent data userdata tar msg scenemsg =
    { init : PortableComponentInit userdata msg data
    , update : PortableComponentUpdate data userdata tar msg scenemsg
    , updaterec : PortableComponentUpdateRec data userdata tar msg scenemsg
    , view : PortableComponentView userdata data
    , matcher : Matcher data tar
    }
```

The record you define for your portable component. Differences from `ConcreteUserComponent`:

1. No `bdata` (base data) — portable components are self-contained per instance.
2. Environment is always `Env () userdata` — no scene common data.
3. `view` returns plain `Renderable`, not `(Renderable, Int)` — z-index is passed at translation time.

#### Type sugars for portable lifecycle

```elm
type alias PortableComponentInit userdata msg data =
    Env () userdata -> msg -> data

type alias PortableComponentUpdate data userdata tar msg scenemsg =
    Env () userdata -> UserEvent -> data -> ( data, List (MMsg tar msg scenemsg userdata), ( Env () userdata, Bool ) )

type alias PortableComponentUpdateRec data userdata tar msg scenemsg =
    Env () userdata -> msg -> data -> ( data, List (MMsg tar msg scenemsg userdata), Env () userdata )

type alias PortableComponentView userdata data =
    Env () userdata -> data -> Renderable

type alias PortableComponentStorage cdata userdata gtar gmsg bdata scenemsg =
    gmsg -> Env cdata userdata -> AbstractComponent cdata userdata gtar gmsg bdata scenemsg
```

#### `PortableMsgCodec`

```elm
type alias PortableMsgCodec specificmsg generalmsg =
    { encode : generalmsg -> specificmsg
    , decode : specificmsg -> generalmsg
    }
```

- `encode`: called when an outer message enters the portable component.
- `decode`: called when the portable component emits a message to sibling components / parent layer.

Return "null" specific/general messages for values that have no direct mapping.

#### `PortableTarCodec`

```elm
type alias PortableTarCodec specifictar generaltar =
    { encode : generaltar -> specifictar
    , decode : specifictar -> generaltar
    }
```

Same idea as `PortableMsgCodec` but for targets.

#### `translatePortableComponent`

```elm
translatePortableComponent
    : ConcretePortableComponent data userdata tar msg scenemsg
    -> PortableTarCodec tar gtar
    -> PortableMsgCodec msg gmsg
    -> bdata     -- placeholder base data (never read, just needs the right type)
    -> Int       -- z-index
    -> ConcreteUserComponent data cdata userdata gtar gmsg bdata scenemsg
```

Convert a `ConcretePortableComponent` into a `ConcreteUserComponent` fit for the scene's general component system.

:::note
Not exposed from the module — used internally by `genPortableComponent`. Listed here for completeness.
:::

#### `genPortableComponent`

```elm
genPortableComponent
    : ConcretePortableComponent data userdata tar msg scenemsg
    -> PortableTarCodec tar gtar
    -> PortableMsgCodec msg gmsg
    -> bdata
    -> Int
    -> PortableComponentStorage cdata userdata gtar gmsg bdata scenemsg
```

Convenience wrapper: `translatePortableComponent` followed by `abstract`. Returns a storage that accepts an init `gmsg` and env, ready to be stored alongside regular user components.

---

### `Messenger.Component.InitUpdateComponent`

Experimental component variant that has a **separate one-shot `initUpdate` function** invoked instead of `update` on the very first update call.

Useful when the first tick needs to run logic that depends on environment state or peer components (which `init` can't access).

#### `ConcreteIUComponent`

```elm
type alias ConcreteIUComponent cdata data userdata tar msg bdata scenemsg =
    { init : ComponentInit cdata userdata msg data bdata
    , initUpdate : ComponentUpdate cdata data userdata scenemsg tar msg bdata
    , update : ComponentUpdate cdata data userdata scenemsg tar msg bdata
    , updaterec : ComponentUpdateRec cdata data userdata scenemsg tar msg bdata
    , view : ComponentView cdata userdata data bdata
    , matcher : ComponentMatcher data bdata tar
    }
```

Same fields as `ConcreteUserComponent` plus **`initUpdate`**, which runs in place of `update` on the first update call. Subsequent calls use `update`.

#### `genIUComponent`

```elm
genIUComponent
    : ConcreteIUComponent cdata data userdata tar msg bdata scenemsg
    -> ComponentStorage cdata userdata tar msg bdata scenemsg
```

Generate a component storage from a `ConcreteIUComponent`. Internally wraps the user's `data` with a boolean flag tracking whether `initUpdate` has run, so the dispatcher can pick the right function.

---

## Misc

### `Messenger.Misc.KeyCode`

Named constants for common JavaScript `keyCode` values and mouse-button numbers. Saves you from writing magic numbers.

**Keyboard:**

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

**Mouse:**

| Constant | Value |
|---|---|
| `mouseLeftButton` | 0 |
| `mouseMidButton` | 1 |
| `mouseRightButton` | 2 |

**Example:**

```elm
import Set
import Messenger.Misc.KeyCode as KC

if Set.member KC.space env.globalData.pressedKeys then
    -- space is held
    ...
```

For the full list of key codes, see the [MDN reference](https://www.toptal.com/developers/keycode).

### `Messenger.Misc.RNG`

Lightweight helpers over `elm/random` that seed, step, and return the value in one call. Use a per-frame integer (timestamp or frame counter) as the seed.

#### `genRandomInt`

```elm
genRandomInt : Int -> ( Int, Int ) -> Int
genRandomInt seed ( lo, hi ) =
    ...
```

Return a single random integer in the inclusive range `[lo, hi]`.

**Example:**

```elm
import Messenger.Misc.RNG exposing (genRandomInt)

let
    seed = floor env.globalData.currentTimeStamp
    damage = genRandomInt seed ( 5, 10 )  -- 5..10 inclusive
in
...
```

#### `genRandomListInt`

```elm
genRandomListInt : Int -> Int -> ( Int, Int ) -> List Int
genRandomListInt seed n ( lo, hi ) =
    ...
```

Return a list of `n` random integers in the inclusive range `[lo, hi]`.

**Example:**

```elm
genRandomListInt (floor env.globalData.currentTimeStamp) 10 ( 0, 100 )
-- -> [ 42, 7, 91, 33, 15, 68, 4, 50, 80, 23 ]  (deterministic per seed)
```

:::warning
Both helpers seed and step in one call — calling them twice with the same seed returns the **same** number/list. For multiple independent values in one frame, vary the seed (`seed`, `seed + 1`, …) or drop down to `elm/random` directly for proper seed threading.
:::

### `Messenger.Scene.VSR`

Run extra scenes **inside** your own user code — for previews, stacked scenes, transitions, and pause overlays. See the dedicated [Virtual Scene Runner](./vsr.md) page for usage patterns.

#### `VSR`

```elm
type alias VSR userdata scenemsg =
    { env : Env () userdata
    , scene : MAbstractScene userdata scenemsg
    }
```

A self-contained runnable scene with its own `env` (independent `globalData`, timers, camera) and an abstracted scene body.

#### `updateVSR`

```elm
updateVSR
    : VSR userdata scenemsg
    -> UserEvent
    -> ( VSR userdata scenemsg, List (SceneOutputMsg scenemsg userdata) )
```

Feed a `UserEvent` into the virtual scene. Returns the updated VSR and any `SceneOutputMsg`s the scene emitted (your code decides whether to forward them to the real core or drop them).

**Tick handling:** On `Tick delta`, `updateVSR` advances **all four** timers in the virtual scene's `globalData` (`sceneStartTime`, `sceneStartFrame`, `globalStartTime`, `globalStartFrame`). These are scoped to the VSR's lifetime — they're separate from the real core's timers.

#### `viewVSR`

```elm
viewVSR : VSR userdata scenemsg -> Renderable
```

Render the virtual scene using its own env. Returns a `Renderable` you can composite into your outer view (wrap with `REGL.group` effects, scale, etc.).

---

## GlobalComponents

All three bundled global components live under `Messenger.GlobalComponents.*.Model` and expose a `genGC` function returning a `GlobalComponentStorage`. Register them in `GlobalComponents.elm` (startup) or emit `Parent <| SOMMsg <| SOMLoadGC (...)` at runtime.

See the main [Global Component](./gc.md) page for overall usage.

### `Messenger.GlobalComponents.FPS.Model`

Draw an FPS counter in the top-left corner. Averages over the last 10 `Tick` deltas.

#### `InitOption`

```elm
type alias InitOption =
    { fontSize : Float
    , font : String    -- must be in allFont; "consolas" works with default REGL JS
    }
```

#### `genGC`

```elm
genGC : InitOption -> Maybe GCTarget -> GlobalComponentStorage userdata scenemsg
```

`Maybe GCTarget` overrides the default id `"fps"`. Pass `Nothing` for the default.

**Example:**

```elm
import Messenger.GlobalComponents.FPS.Model as FPS

allGlobalComponents =
    [ FPS.genGC { fontSize = 20, font = "consolas" } Nothing
    ]
```

### `Messenger.GlobalComponents.AssetLoading.Model`

Show a spinning-dots loading screen while resources are still being fetched. The GC auto-terminates (sets `dead = True`) as soon as `loadedResNum == totResNum`.

#### `InitOption`

```elm
type alias InitOption = {}
```

No configuration at present.

#### `genGC`

```elm
genGC : Maybe GCTarget -> GlobalComponentStorage userdata scenemsg
```

**Example:**

```elm
import Messenger.GlobalComponents.AssetLoading.Model as AssetLoading

allGlobalComponents =
    [ AssetLoading.genGC Nothing
    ]
```

### `Messenger.GlobalComponents.Transition`

Scene-change transitions. The effect is split across three sub-modules:

- `Transition.Model` — the GC itself and top-level SOM helpers.
- `Transition.Base` — transition types and generators.
- `Transition.Transitions` — ready-made fade effects (`fadeOut`, `fadeInWithColor`, …).

For a conceptual overview and examples, see [Global Component § Transition](./gc.md#transition).

#### Types (`Transition.Base`)

```elm
type Transition
    = NMTransition NoMixTransition
    | MTransition MixTransition

type alias SingleTrans = Renderable -> Float -> Renderable
type alias DoubleTrans = Renderable -> Renderable -> Float -> Renderable

type alias NoMixTransition =
    { currentTransition : Float
    , outT : Float
    , inT : Float
    , outTrans : SingleTrans
    , inTrans : SingleTrans
    }

type alias MixTransition =
    { currentTransition : Float
    , t : Float
    , trans : DoubleTrans
    }
```

- **`SingleTrans`** — called once per stage (old-scene-fade-out, new-scene-fade-in). Receives the stage's renderable and a `0..1` progress.
- **`DoubleTrans`** — used by **mixed** transitions: both scenes run simultaneously, and the function blends them based on progress.

#### Transition generators (`Transition.Base`)

##### `genNoMixTransition`

```elm
genNoMixTransition
    : ( SingleTrans, Duration )   -- out (old scene fading away)
    -> ( SingleTrans, Duration )  -- in  (new scene appearing)
    -> Transition
```

Build a sequential transition. The old scene runs `outTrans` for `outT` ms, then the new scene runs `inTrans` for `inT` ms.

##### `genMixTransition`

```elm
genMixTransition : ( DoubleTrans, Duration ) -> Transition
```

Build a mixed transition — both scenes run concurrently for `t` ms and are blended by the `DoubleTrans`.

##### `nullTransition`

```elm
nullTransition : SingleTrans
nullTransition r _ =
    r
```

A pass-through `SingleTrans` that returns the scene unchanged. Pair it with a non-null in/out to skip one side of a sequential transition (e.g., instant cut then fade-in).

#### Built-in effects (`Transition.Transitions`)

**Single-stage effects (for sequential mode):**

| Function | Signature | Effect |
|---|---|---|
| `fadeOut` | `SingleTrans` | scene → black |
| `fadeIn` | `SingleTrans` | black → scene |
| `fadeOutWithColor` | `Color -> SingleTrans` | scene → solid color |
| `fadeInWithColor` | `Color -> SingleTrans` | solid color → scene |
| `fadeOutWithRenderable` | `Renderable -> SingleTrans` | scene → provided renderable |
| `fadeInWithRenderable` | `Renderable -> SingleTrans` | provided renderable → scene |
| `fadeOutImg` | `String -> Bool -> SingleTrans` | scene → black via grayscale mask image; `Bool` inverts the mask |
| `fadeInImg` | `String -> Bool -> SingleTrans` | black → scene via grayscale mask image |

**Double-stage effects (for mixed mode):**

| Function | Signature | Effect |
|---|---|---|
| `fadeMix` | `DoubleTrans` | linear crossfade between two scenes |
| `fadeImgMix` | `String -> Bool -> DoubleTrans` | crossfade using a grayscale mask as the dissolve pattern |

The mask argument (`String`) for the `Img*` variants is a texture **name** registered in `allTexture`. A sample gradient image lives at [`elm-regl/docs/asset/mask.jpg`](https://github.com/elm-messenger/elm-regl/blob/main/docs/asset/mask.jpg).

All these effects are implemented on top of the REGL compositors `linearFade` and `imgFade` — see [Compositors](../rendering/compositors.md) if you want to write your own.

#### SOM helpers (`Transition.Model`)

##### `InitOption`

```elm
type alias InitOption scenemsg =
    { transition : Transition
    , scene : ( String, Maybe scenemsg )   -- target scene name + init msg
    , filterSOM : Bool                     -- filter SOMChangeScene / SOMLoadGC from old scene?
    }
```

Pass this to `genGC` if you need full control.

##### `genGC`

```elm
genGC : InitOption scenemsg -> Maybe GCTarget -> GlobalComponentStorage userdata scenemsg
```

Low-level generator — produces the Transition GC from an explicit `InitOption`. For most cases use the SOM helpers below instead.

##### `genTransitionSOM`

```elm
genTransitionSOM
    : Transition
    -> ( String, Maybe scenemsg )
    -> Bool
    -> SceneOutputMsg scenemsg userdata
```

Emit a `SOMLoadGC` that loads the Transition GC. Use this when you have already built a `Transition` (via `genNoMixTransition` or `genMixTransition`) and want explicit control of the `filterSOM` flag.

##### `genSequentialTransitionSOM`

```elm
genSequentialTransitionSOM
    : ( SingleTrans, Duration )
    -> ( SingleTrans, Duration )
    -> ( String, Maybe scenemsg )
    -> SceneOutputMsg scenemsg userdata
```

One-call helper for sequential transitions. `filterSOM = True` is applied automatically (so the old scene can't preempt the transition).

**Example — black-screen fade to scene "B":**

```elm
genSequentialTransitionSOM
    ( fadeOut, Duration.seconds 1.5 )
    ( fadeIn,  Duration.seconds 1.0 )
    ( "B", Nothing )
```

##### `genMixedTransitionSOM`

```elm
genMixedTransitionSOM
    : ( DoubleTrans, Duration )
    -> ( String, Maybe scenemsg )
    -> SceneOutputMsg scenemsg userdata
```

One-call helper for mixed (simultaneous) transitions.

**Example — crossfade to scene "B":**

```elm
genMixedTransitionSOM
    ( fadeMix, Duration.seconds 1 )
    ( "B", Nothing )
```

---

## Version Compatibility

| messenger-extra | messenger-core | elm-regl |
|---|---|---|
| 5.1.1 | 17.x | 10.x |

Check `elm.json` in your project, and `package.elm-lang.org/packages/linsyking/messenger-extra/latest` for the current release.
