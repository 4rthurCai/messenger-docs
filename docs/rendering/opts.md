---
sidebar_position: 4
---

# Global Rendering Options

The `UserConfig` record in `MainConfig.elm` exposes the top-level knobs that control the REGL renderer. The relevant fields are:

## `virtualSize`

```elm
virtualSize : { width : Float, height : Float }
```

The virtual canvas size. All positions and sizes in render commands are in this coordinate system. Messenger auto-scales to fill the browser window while preserving the aspect ratio — pick a ratio that fits your target aspect (e.g., `1920 × 1080` for 16:9, `1440 × 1080` for 4:3).

**Default (template):** `{ width = 1920, height = 1080 }`.

## `enabledProgram`

```elm
enabledProgram : EnabledBuiltinProgram

type EnabledBuiltinProgram
    = NoBuiltinProgram
    | CustomBuiltinProgramList (List String)
    | TextOnlyBuiltinProgram
    | BasicShapesBuiltinProgram
    | CommonBuiltinProgram
    | AllBuiltinProgram
```

Which builtin REGL programs to compile at startup. Every builtin command (`P.rect`, `P.textbox`, etc.) requires a compiled program; compiling all of them takes time and WebGL resources, so disabling unused ones speeds up startup.

- **`AllBuiltinProgram`** (recommended): enable everything — no startup tradeoffs except slightly longer cold start.
- **`NoBuiltinProgram`**: disable all builtins. You must register every program yourself via `ProgramRes`.
- **`TextOnlyBuiltinProgram`**: just the text-rendering programs.
- **`BasicShapesBuiltinProgram`**: triangles, quads, rectangles, circles, lines.
- **`CommonBuiltinProgram`**: basic shapes + textures (covers most games).
- **`CustomBuiltinProgramList names`**: explicit list of program names to enable (see elm-regl source for available names).

See [Custom Programs](./custom_programs.md) for adding your own.

## `fboNum`

```elm
fboNum : Int
```

Initial number of **Frame Buffer Objects (FBOs)** to allocate. Every `REGL.group` uses one FBO for its contents; nested `group`s and effects use more. Default is `10`.

**Notes:**

- FBOs are reused across frames — if your scene has 8 nested groups, you only need `8` total (not 8 per frame).
- If runtime demands exceed the pool, more are allocated automatically and the pool grows — you only need to tune this if startup latency matters.

## `timeInterval`

```elm
timeInterval : REGL.TimeInterval
```

Controls the frame rate. See [Tick Event](../event/tick.md) for details. Can be changed at runtime via `SOMChangeFPS`.

## `debug`

```elm
debug : Bool
```

Enable development helpers. When `True`:

- Press **F1** to open a scene-switcher prompt.
- Press **F2** to set the volume via a prompt.

Turn off in release builds so players can't hotkey into arbitrary scenes.

## `initScene` / `initSceneMsg`

```elm
initScene : String
initSceneMsg : Maybe scenemsg
```

The first scene to load when the game starts, and the optional init message passed to it. The `initScene` string must match a key in `AllScenes.elm`.

## `globalDataCodec`

```elm
globalDataCodec :
    { encode : UserViewGlobalData userdata -> String
    , decode : String -> UserViewGlobalData userdata
    }
```

Serializer/deserializer for local-storage persistence. See [LocalStorage](../advanced/localstorage.md).

## `ports`

```elm
ports : PortDefs
```

The ports that the user must provide to the messenger (wired up in `Lib/Ports.elm` and `public/elm-messenger.js`). You only touch this if you need to add your own extra ports.
