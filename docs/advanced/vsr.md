---
sidebar_position: 5
---

# Virtual Scene Runner

:::warning
This feature is provided in the `messenger-extra` package.
:::

:::tip Architecture
VSR is a way to run an extra scene **inside** your user code — it sits in the [User Code zone](../intro/architecture.md#1-user-code-zone) and uses the same low-level helpers (`abstract`, `unroll`) that the core's [Update dispatch](../intro/architecture.md#3-update-dispatch-center-of-core-code) uses internally to drive the main scene.
:::

Users may want to run multiple scenes simultaneously, or use stacked scenes (which can remember your previous scene automatically).

Messenger provides several functions to allow users to run scenes in user code, like running "virtual machines".

The API is very simple, in `Messenger.Scene.VSR`:

```elm
{-| Virtual Scene Runner
-}
type alias VSR userdata scenemsg =
    { env : Env () userdata
    , scene : MAbstractScene userdata scenemsg
    }

{-| Update the VSR.
-}
updateVSR : VSR userdata scenemsg -> UserEvent -> ( VSR userdata scenemsg, List (SceneOutputMsg scenemsg userdata) )
updateVSR vsr evnt =

{-| View the VSR.
-}
viewVSR : VSR userdata scenemsg -> Renderable
```

So a `VSR` is just a `Env` with an abstract scene.

`updateVSR` and `viewVSR` are very straightforward. They are used to update and view the virtual scene.

But how to get the `scene`?

In global components, the common data `GCCommonData` is just `MAbstractScene` so we could get it easily.

For normal user code, if there is a scene defined as:

```elm
scene : SceneStorage UserData SceneMsg
```

Users could generate an abstract scene by initialize it with an initialization message and environment, since its type is:

```elm
type alias SceneStorage userdata scenemsg =
    Maybe scenemsg -> Env () userdata -> MAbstractScene userdata scenemsg
```

## VSR API Reference

### `VSR`

```elm
type alias VSR userdata scenemsg =
    { env : Env () userdata
    , scene : MAbstractScene userdata scenemsg
    }
```

A self-contained runnable scene. The `env` is the virtual scene's own environment (with its own `globalData` for timing, camera, etc.) — it is **not** shared with the outer scene. The `scene` is the abstracted scene body.

:::tip
To create a VSR, pair the outer `Env () userdata` with a newly-abstracted scene:

```elm
vsr =
    { env = outerEnv
    , scene = mySceneStorage initMsg outerEnv
    }
```

Inside a global component you already have `GCCommonData` = `MAbstractScene`, so you can build a VSR from the GC's `env` directly.
:::

### `updateVSR`

```elm
updateVSR : VSR userdata scenemsg
         -> UserEvent
         -> ( VSR userdata scenemsg, List (SceneOutputMsg scenemsg userdata) )
```

Feed a `UserEvent` into the virtual scene. Returns the updated VSR and any `SceneOutputMsg`s the scene emitted.

**Tick handling:** On `Tick delta`, `updateVSR` advances **all** four timers in the virtual scene's `globalData` — `sceneStartTime`, `sceneStartFrame`, `globalStartTime`, `globalStartFrame`. This is different from the core runtime, which only resets `sceneStart*` on a scene change — the VSR's timers are scoped to the virtual scene's lifetime.

**Notes:**

- The emitted `SceneOutputMsg`s are yours to interpret. You can forward them to the real core (`Parent <| SOMMsg <| ...`), filter them, or ignore them entirely.
- The virtual scene's `env.commonData` stays `()` — VSRs run the scene body, not layer/component common data.

### `viewVSR`

```elm
viewVSR : VSR userdata scenemsg -> Renderable
```

Render the virtual scene using its own env. Returns a `Renderable` suitable for compositing into the caller's view.

**Example — mini-map overlay:**

```elm
view env data =
    group []
        [ MainScene.view env data
        , viewVSR data.miniMapVsr
            |> REGL.group [ E.pixilation 4 ]
        ]
```

## Practical Usage

Common VSR use cases:

- **Scene preview / thumbnail**: Keep a VSR running at a low tick rate and draw it scaled down as a preview.
- **Paused scene snapshot during a transition**: The Transition GC stashes the outgoing scene as a VSR so it can still render while the new scene initializes.
- **Stacked scenes** (e.g. pause menu over gameplay): Freeze the underlying scene as a VSR, stop feeding it `Tick`s, and layer a new scene on top.
