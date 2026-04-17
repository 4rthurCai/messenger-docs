---
sidebar_position: 1
---

# Audio System

:::tip Architecture
Audio is driven through `SOMMsg`s (`SOMPlayAudio`, `SOMStopAudio`, `SOMTransformAudio`, `SOMSetVolume`) routed through the core's [SOMHandler](../intro/architecture.md#somhandler). Active audio streams live in `audioRepo` inside [Core Data](../intro/architecture.md#6-core-data).
:::

Messenger provides a *stateful* audio player, which is based on a Javascript audio player and its [elm wrapper](https://package.elm-lang.org/packages/MartinSStewart/elm-audio/latest/).

Like text and texture rendering, audio also needs resource files in `Resources.elm`. Before playing any audio, please define them in `allAudio`:

```elm
{-| All audio assets.

The format is similar to `allTexture`.

Example:

        [ ( "test", AudioRes "assets/test.ogg" )
        ]

-}
allAudio : ResourceDefs
allAudio =
```

Then, you are ready to play audio in Messenger. All the audio operations are implemented as SOM calls.

## Audio Abstraction

Messenger provides an infinite number of audio *channels* that could play an audio file.

One audio channel could play multiple audio files at a time, and different audio channels could also play different audio concurrently.

When an audio file is playing, it becomes a *playing stream*. There may be multiple playing stream for a single file.

The playing stream could be found by the channel ID and the audio name.

:::tip
See [demo](https://github.com/elm-messenger/messenger-core/blob/main/test/src/Scenes/Audio/Model.elm).
:::

## Audio API Reference

Two helper functions in `Messenger.Audio.Audio` complement the SOM-based audio operations:

### `newAudioChannel`

```elm
newAudioChannel : InternalData -> Int
```

Generate a unique audio channel ID that is not currently used by any playing stream.

**Parameters:**

- `InternalData`: Pass `env.globalData.internalData`. The function inspects the list of currently playing audio to find an unused channel number.

**Returns:**

- An `Int` that is one greater than the highest currently-playing channel, or `0` if nothing is playing.

**When to use:**

When you want to play a sound effect without affecting (and without being affected by) other audio streams, particularly when you might call `SOMStopAudio (AudioChannel n)` later. For one-off sound effects that don't need to be stopped, any hard-coded channel works.

**Example:**

```elm
import Messenger.Audio.Audio exposing (newAudioChannel)

-- In an update function
let
    channel =
        newAudioChannel env.globalData.internalData
in
( data
, [ Parent <| SOMMsg <| SOMPlayAudio channel "explosion" (AOnce Nothing) ]
, ( env, False )
)
```

:::note
Similar to how you would generate a unique entity ID (`genUID`). The channel number is only unique **at the time of the call** — if you delay using it, another stream may claim it.
:::

### `audioDuration`

```elm
audioDuration : InternalData -> String -> Maybe Duration
```

Get the duration of a loaded audio resource.

**Parameters:**

- `InternalData`: Pass `env.globalData.internalData`.
- `String`: The audio resource name (as registered in `allAudio`).

**Returns:**

- `Just Duration` if the audio is loaded (you can extract seconds via `Duration.inSeconds`).
- `Nothing` if no audio with that name is registered or loaded.

**Example:**

```elm
import Duration
import Messenger.Audio.Audio exposing (audioDuration)

case audioDuration env.globalData.internalData "bgm" of
    Just d ->
        let
            seconds =
                Duration.inSeconds d
            -- seconds == 123.45
        in
        ...

    Nothing ->
        -- audio not loaded yet
        ...
```

:::tip
Useful for syncing gameplay events to music (e.g., "play this cutscene for the duration of the track"), or to decide when a one-shot audio will finish.
:::
