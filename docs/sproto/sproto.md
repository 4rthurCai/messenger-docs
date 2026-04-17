---
sidebar_position: 1
---

# Scene Prototype

:::tip Architecture
Scene prototypes live in the **User Code zone** of the [Runtime Architecture diagram](../intro/architecture.md#1-user-code-zone). They are *not* a new architectural primitive — a "level" is still an ordinary Scene. The prototype is a code-reuse pattern that parameterizes a scene's `init` over per-level `idata`.
:::

It's common that there are multiple scenes and their contents are similar. For example, in the game [Reweave](https://github.com/linsyking/Reweave/), there are many _levels_ and all of them are scenes with very similar functionalities. Do we really need to create a separate scene for every level?

Messenger scenes are flexible enough to make a scene virtual, or a **prototype**. Here, prototype means that users can create a real scene by calling a `genScene` function in the prototype by giving it some parameters it needs.

Take _Reweave_ as an example, all the game levels are generated from a single `SceneProto`. The data used to instantiate a scene prototype includes all the components, background items, player data, etc.

`SceneProto` is so useful that Messenger core provides some type sugar and helper functions, and Messenger CLI provides a handy command to create scene prototypes (sceneproto in short).

All the CLI commands we used before may add an extra `--proto` or `-p` argument to indicate that this scene/layer/component is created in `SceneProtos` directory instead of `Scenes` directory.

Besides, CLI adds a new command called "level". Users can create levels of sceneprotos:

```bash
messenger level <SceneProto Name> <Level Name>
```

This will create a scene added to `Scenes` directory and `AllScenes.elm` file.

## Scene Prototype API

The key helpers for scene prototypes are `initCompose`, the `LayeredScene*` / `RawScene*` init-type sugars, and `LevelComponentStorage`.

### `LayeredSceneProtoInit` / `LayeredSceneLevelInit`

```elm
type alias LayeredSceneProtoInit cdata userdata tar msg scenemsg idata =
    Env () userdata -> Maybe idata -> LayeredSceneData cdata userdata tar msg scenemsg

type alias LayeredSceneLevelInit userdata scenemsg idata =
    Env () userdata -> Maybe scenemsg -> Maybe idata
```

- **`LayeredSceneProtoInit`** is the proto's init: it knows how to build a full `LayeredSceneData` from some level-supplied `idata`. This is where you initialize components and common data.
- **`LayeredSceneLevelInit`** is the level's init: it produces the `Maybe idata` from the incoming `Maybe scenemsg`. This is where you define what makes this *particular* level unique (positions, enemies, music…).

### `RawSceneProtoInit` / `RawSceneProtoLevelInit`

```elm
type alias RawSceneProtoInit data userdata idata =
    Env () userdata -> Maybe idata -> data

type alias RawSceneProtoLevelInit userdata scenemsg idata =
    Env () userdata -> Maybe scenemsg -> Maybe idata
```

The raw-scene equivalents — same semantics but operating on a raw scene's `data` instead of `LayeredSceneData`.

### `initCompose`

```elm
-- In Messenger.Scene.LayeredScene:
initCompose : LayeredSceneProtoInit cdata userdata tar msg scenemsg idata
           -> LayeredSceneLevelInit userdata scenemsg idata
           -> LayeredSceneInit cdata userdata tar msg scenemsg

-- In Messenger.Scene.RawScene:
initCompose : RawSceneProtoInit data userdata idata
           -> RawSceneProtoLevelInit userdata scenemsg idata
           -> RawSceneInit data userdata scenemsg
```

Glues a proto-init and a level-init into one `*SceneInit`, which you pass to `genLayeredScene` or `genRawScene`.

**How it works (layered):**

```elm
initCompose pinit linit env scenemsg =
    pinit env (linit env scenemsg)
```

So the level first converts the incoming scene message into `idata`, and the proto then converts that `idata` into the full scene. The CLI template wires `initCompose` for you in each level's `Model.elm`.

### `LevelComponentStorage`

```elm
type alias LevelComponentStorage cdata userdata tar msg bdata scenemsg =
    Env cdata userdata -> AbstractComponent cdata userdata tar msg bdata scenemsg
```

A partial application of `ComponentStorage`: the `msg` is already baked in, but `env` is still needed. This lets a level pre-specify its components' init messages without knowing the eventual scene env.

The level `Init.elm` typically holds a `List LevelComponentStorage`, which the proto's init traverses (`List.map (\f -> f env) ...`) to produce the fully abstracted component list.

See the [Space Shooter example](./spaceshooter.md) for a full walkthrough.
