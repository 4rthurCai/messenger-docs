---
sidebar_position: 6
---

# Dynamic Asset Loading

:::warning
Experimental feature. Small games should load all game assets at the beginning of the game.
:::

:::tip Architecture
`SOMLoadResource` is a SOM, so it goes through [SOMHandler](../intro/architecture.md#somhandler). The loaded resource is deposited into [Core Data](../intro/architecture.md#6-core-data) (`internalData.sprites` / `fonts` / `programs` / `audioRepo`), where every subsequent frame's `view` and `update` can read it via `env.globalData.internalData`.
:::

Messenger provides a SOM call `SOMLoadResource` to load resources at runtime.

The definition is:

```elm
SOMLoadResource String ResourceDef
```

**Parameters:**

- `String`: the name under which the resource will be registered (what you'll reference in render commands).
- `ResourceDef`: the resource definition, same as used in `Resources.elm`:
  - `TextureRes path (Maybe REGL.TextureOptions)` — texture (image).
  - `AudioRes path` — audio file.
  - `FontRes pngPath jsonPath` — MSDF font.
  - `ProgramRes program` — custom REGL program.

It is the same as you define your font, texture, or audio assets.

**Effects:**

- The resource is loaded asynchronously. No event is triggered on completion.
- Once loaded, the resource is inserted into `globalData.internalData.sprites` / `audioRepo` / `fonts` / `programs` and can be used like any other asset.
- The total resource counter `totResNum` in `internalData` is incremented when the SOM is processed; `loadedResNum` is incremented when the load actually completes.

**Checking progress:**

```elm
let
    loaded = env.globalData.internalData.loadedResNum
    total = env.globalData.internalData.totResNum
    ready = loaded == total
in
...
```

You could check if all assets are loaded by `globalData.internalData.loadedResNum == globalData.internalData.totResNum`.

All the assets are loaded in `internalData`, so it is also possible to directly inspect the `internalData`.

**Example — load a level's boss sprite on demand:**

```elm
-- In a layer's update at the level start:
( data
, [ Parent <| SOMMsg <|
        SOMLoadResource "boss-sprite" (TextureRes "assets/boss.png" Nothing)
  , Parent <| SOMMsg <|
        SOMLoadResource "boss-theme" (AudioRes "assets/boss.mp3")
  ]
, ( env, False )
)
```
