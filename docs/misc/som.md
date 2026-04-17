---
sidebar_position: 1
---

# SOM Calls

`SOMMsg`s are low-level APIs (like system calls in OS) that can directly interact with the core. Users can send `SOMMsg` in any general model.

:::tip Architecture
SOMs are handled by the core's **SOMHandler** subsystem, which routes each SOM to `Side Effects` (ports / WebGL / audio) and/or `GlobalData` updates. See [Runtime Architecture § Output Pipeline](../intro/architecture.md#4-output-pipeline-right-side-of-core-code) for the complete flow.
:::

## `SOMChangeScene`

**Definition:** `SOMChangeScene ( Maybe scenemsg ) String`

This message is used to change to another scene.

**Parameters:**

- `Maybe scenemsg`: The initialization message for the target scene. Use `Just msg` to pass data to the new scene (e.g., a level config or initial player state), or `Nothing` if the scene does not need any init data. The message type is the user-defined `SceneMsg` in `Lib/Base.elm`.
- `String`: The target scene name. This must match a key registered in `AllScenes.elm`. If the name does not exist, the message is silently ignored (the current scene continues running).

**Effects:**

When this SOM is handled by the core, the following happens in order:

1. The current scene is destroyed (its abstract state is replaced).
2. `sceneStartTime` and `sceneStartFrame` in `globalData` are reset to `0`.
3. `globalData.currentScene` is updated to the new scene name.
4. The new scene's `init` function is called with the `Env` (where `commonData = ()`) and `Maybe scenemsg`.

**Example:**

```elm
-- Change to the "SelectLevel" scene without init data
Parent <| SOMMsg <| SOMChangeScene Nothing "SelectLevel"

-- Change to a "Game" scene with an init data carrying the level
Parent <| SOMMsg <| SOMChangeScene (Just <| GameInitData { level = 3 }) "Game"
```

:::tip
Global data (including `userData`, `volume`, `globalStartTime`, `camera`) is **not** reset when changing scenes. Only scene-level data and timers are reset.
:::

## `SOMPlayAudio`

**Definition:** `SOMPlayAudio Int String AudioOption`

Play an audio file.

**Parameters:**

- `Int`: Channel ID. Channels are virtual and unbounded — any positive integer works. Multiple audio files can play on the same channel simultaneously; stopping a channel stops all audio on it. Use `newAudioChannel : InternalData -> Int` (from `Messenger.Audio.Audio`) to generate a unique channel ID when you don't want to collide with existing playing audio.
- `String`: Audio name. Must match a key registered in `allAudio` in `src/Lib/Resources.elm`. If the name is not found, the audio is silently dropped.
- `AudioOption`: Playback options. Either `AOnce (Maybe AudioCommonOption)` to play once, or `ALoop (Maybe AudioCommonOption) (Maybe LoopConfig)` to loop. `AudioCommonOption` configures playback `rate` (1.0 = normal speed) and `start` time (`Duration`). Pass `Nothing` for defaults.

**Example:**

```elm
-- Play "bg" on channel 0 once, with default options
Parent <| SOMMsg <| SOMPlayAudio 0 "bg" (AOnce Nothing)

-- Loop "bgm" at 1.5x speed, starting 10s into the track
Parent <| SOMMsg <|
    SOMPlayAudio 1 "bgm" <|
        ALoop (Just { rate = 1.5, start = Duration.seconds 10 }) Nothing
```

See [Audio Basics](../audio/basics.md) for more details.

## `SOMStopAudio`

**Definition:** `SOMStopAudio AudioTarget`

Stop one or more playing audio streams.

**Parameters:**

- `AudioTarget`:
  - `AllAudio` — stop every audio on every channel
  - `AudioChannel Int` — stop all audio playing on the given channel
  - `AudioName Int String` — stop only the specific named audio on the given channel (leaves other audio on the same channel playing)

**Example:**

```elm
-- Stop everything (e.g., on game over)
Parent <| SOMMsg <| SOMStopAudio AllAudio

-- Stop only the background track on channel 0
Parent <| SOMMsg <| SOMStopAudio (AudioName 0 "bg")
```

See [Audio Basics](../audio/basics.md) for more details.

## `SOMTransformAudio`

**Definition:** `SOMTransformAudio AudioTarget (Audio -> Audio)`

Apply a transformation (such as volume change or fade) to a playing audio stream in real time.

**Parameters:**

- `AudioTarget`: Same as `SOMStopAudio` — pick all audio, a channel, or a specific named stream.
- `Audio -> Audio`: A transformation function from [elm-audio](https://package.elm-lang.org/packages/MartinSStewart/elm-audio/latest/Audio). Common choices: `scaleVolume`, `scaleVolumeAt`, `offsetBy`.

**Example:**

```elm
-- Halve the volume of the background track
Parent <| SOMMsg <|
    SOMTransformAudio (AudioName 0 "bg") (Audio.scaleVolume 0.5)
```

See [Audio Transformation](../audio/transform.md) for more details.

## `SOMAlert`

**Definition:** `SOMAlert String`

Show a browser alert dialog (`window.alert`).

**Parameters:**

- `String`: The message text to show in the alert.

**Notes:**

- Blocks JavaScript execution until the user dismisses the dialog. Use sparingly — prefer in-game UI for most messages.
- Useful for debugging or critical error messages.

**Example:**

```elm
Parent <| SOMMsg <| SOMAlert "Game Over!"
```

## `SOMPrompt`

**Definition:** `SOMPrompt String String`

Show a browser [prompt](https://developer.mozilla.org/en-US/docs/Web/API/Window/prompt) dialog to get text input from the user.

**Parameters:**

- `String` (first): The `name` identifier for the prompt. You'll use this to match the response.
- `String` (second): The `title` shown to the user as the prompt question.

**Effects:**

When the user submits input (or cancels), the core sends a `Prompt String String` event to the current scene. The first argument is the prompt `name` (so you can distinguish multiple prompts), and the second is the user's input (empty on cancel).

**Example:**

```elm
-- In some layer/component update function:
Parent <| SOMMsg <| SOMPrompt "playerName" "Please enter your name:"

-- Later, in the update function, handle the response:
update env evt data =
    case evt of
        Prompt "playerName" result ->
            ( { data | name = result }, [], ( env, False ) )

        _ ->
            ( data, [], ( env, False ) )
```

## `SOMSetVolume`

**Definition:** `SOMSetVolume Float`

Set the master audio volume for the game.

**Parameters:**

- `Float`: Volume value, typically in `[0, 1]`. Values above `1` amplify audio (may clip/distort). `0` mutes audio. Negative values are treated as `0`.

**Effects:**

The volume is written to `globalData.volume`, affecting every currently and future playing audio. The change is applied to all channels.

**Example:**

```elm
-- Mute
Parent <| SOMMsg <| SOMSetVolume 0

-- Half volume
Parent <| SOMMsg <| SOMSetVolume 0.5
```

## `SOMSaveGlobalData`

**Definition:** `SOMSaveGlobalData`

Serialize `globalData` (the `UserViewGlobalData` subset) and write it to browser `localStorage`.

**Effects:**

The core calls the `encode` function from your `globalDataCodec` (defined in `MainConfig.elm`) with the current `UserViewGlobalData`, then stores the resulting string in `localStorage`. On next game startup, `decode` reads and restores it.

**When to emit:**

- After the user changes settings (volume, options)
- At level checkpoints (saving progress)
- When the user manually triggers "Save"

**Example:**

```elm
Parent <| SOMMsg <| SOMSaveGlobalData
```

See [Local Storage](../advanced/localstorage).

## `SOMLoadGC`, `SOMUnloadGC`, `SOMCallGC`

### `SOMLoadGC`

**Definition:** `SOMLoadGC (GlobalComponentStorage userdata scenemsg)`

Load a global component at runtime. The global component will be added to the list of active global components and will start receiving update events on the next tick.

**Parameters:**

- `GlobalComponentStorage userdata scenemsg`: A generator obtained from calling a GC's `genGC` function (e.g., `FPS.genGC { fontSize = 20, font = "consolas" } Nothing`). This is a delayed initialization — the storage will be called with the current `Env` when the GC is loaded.

**Notes:**

- If a global component with the same ID (target string) is already loaded, the new one is still loaded — you can have multiple instances with different IDs.
- Global components are updated **before** the current scene's layers and rendered **after** them.

**Example:**

```elm
import Messenger.GlobalComponents.FPS.Model as FPS

-- Load FPS counter at runtime
Parent <| SOMMsg <| SOMLoadGC (FPS.genGC { fontSize = 20, font = "consolas" } Nothing)
```

### `SOMUnloadGC`

**Definition:** `SOMUnloadGC GCTarget`

Remove a global component by its target identifier.

**Parameters:**

- `GCTarget` (a `String`): The ID of the global component to unload. This is the `id` field of the `ConcreteGlobalComponent`, or whatever was passed as the `Maybe GCTarget` argument to `genGlobalComponent`.

**Notes:**

- If no GC with the given target is loaded, nothing happens.
- Alternatively, a GC can unload itself by setting `dead = True` in its base data. `SOMUnloadGC` is typically used by external code (another GC, a scene, or a layer) to remove a GC.

**Example:**

```elm
Parent <| SOMMsg <| SOMUnloadGC "fps"
```

### `SOMCallGC`

**Definition:** `SOMCallGC ( GCTarget, GCMsg )`

Send a message to a loaded global component. The matching GC's `updaterec` function will be invoked with the message.

**Parameters:**

- `GCTarget` (a `String`): The target GC's ID.
- `GCMsg` (a `Json.Decode.Value`): The message payload. Because global components live outside the user's type system, messages must be encoded as JSON values. The target GC is responsible for decoding it.

**Example:**

```elm
import Json.Encode as E

-- Send an arbitrary JSON payload to a GC named "audio-manager"
Parent <| SOMMsg <| SOMCallGC
    ( "audio-manager"
    , E.object [ ( "action", E.string "pause" ) ]
    )
```

See [Global Component](../advanced/gc).

## `SOMChangeFPS`

**Definition:** `SOMChangeFPS REGL.TimeInterval`

Change the frame update frequency at runtime.

**Parameters:**

- `REGL.TimeInterval`:
  - `AnimationFrame` — use the browser's `requestAnimationFrame` (variable rate, typically 60/120 Hz depending on the display)
  - `Millisecond Float` — fixed interval between frames in milliseconds (e.g., `Millisecond 16.67` for ~60fps)

**Notes:**

- The `Tick` event's `delta` will reflect the actual time elapsed since the last frame, so existing time-based logic keeps working.
- Switching to a slower interval saves CPU/battery.

**Example:**

```elm
-- Cap to 30 fps
Parent <| SOMMsg <| SOMChangeFPS (REGL.Millisecond 33.33)

-- Use vsync
Parent <| SOMMsg <| SOMChangeFPS REGL.AnimationFrame
```

## `SOMLoadResource`

**Definition:** `SOMLoadResource String ResourceDef`

Dynamically load a resource at runtime (texture, audio, font, or custom REGL program).

**Parameters:**

- `String`: The key under which this resource will be registered in `internalData`. This is the name you'll reference in render commands.
- `ResourceDef`: The resource definition, same as used in `Resources.elm`:
  - `TextureRes String (Maybe REGL.TextureOptions)` — texture (image)
  - `AudioRes String` — audio file
  - `FontRes String String` — MSDF font (texture path + JSON path)
  - `ProgramRes REGLProgram` — custom REGL program

**Notes:**

- The load is asynchronous. No event is triggered when the load completes; instead, check `globalData.internalData.loadedResNum == globalData.internalData.totResNum`.
- The resource is added to `internalData.sprites` / `audioRepo` / `fonts` / `programs` upon completion.

**Example:**

```elm
-- Load a texture at runtime (e.g., lazy level loading)
Parent <| SOMMsg <|
    SOMLoadResource "boss-sprite" (TextureRes "assets/boss.png" Nothing)
```

See [Dynamic Asset Loading](../advanced/dynamic_asset.md).

## Game Configurations

Users may want to change the settings in `MainConfig.elm` to match their demand. This section explains what each option in that configuration file means.

- `initScene`: The first scene users will see when starting the game
- `initSceneMsg`: The message to start the first scene
- `virtualSize`: The virtual drawing size. Users may use whatever they like but think carefully about the ratio (Support 4:3 or 16:9 screens)
- `debug`: A debug flag. If turned on, users can press `F1` to change to a scene quickly and press `F2` to change volume at any time in the game
- `timeInterval`: The update strategy. See [Tick Event](../event/tick)
- `initGlobalData` and `saveGlobalData`: See [Local Storage](../advanced/localstorage)
- `fboNum`: Number of FBOs to enable at start
- `enabledProgram`: Builtin REGL programs to enable. Options include `NoBuiltinProgram`, `TextOnlyBuiltinProgram`, `BasicShapesBuiltinProgram`, `AllBuiltinProgram` (recommended), or `CustomBuiltinProgramList` with a list of program names
