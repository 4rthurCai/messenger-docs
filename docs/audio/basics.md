---
sidebar_position: 2
---

# Simple Audio Playing

Messenger provides three audio-related SOM calls:

- `SOMPlayAudio Int String AudioOption`
- `SOMStopAudio AudioTarget`
- `SOMTransformAudio AudioTarget (Audio -> Audio)`

For `SOMPlayAudio`, the first parameter is the channel ID, the second is the audio name, the third is playback options.

## `AudioOption`

Audio option is defined as:

```elm
{-| You can play one audio once or loop it.

  - ALoop means the audio will be played repeatedly until a SOMStopAudio is called.
  - AOnce means the audio will be played only once.

-}
type AudioOption
    = ALoop (Maybe AudioCommonOption) (Maybe LoopConfig)
    | AOnce (Maybe AudioCommonOption)
```

**Variants:**

- **`AOnce (Maybe AudioCommonOption)`**: Play the audio once. When it finishes, the stream is automatically removed from its channel.
- **`ALoop (Maybe AudioCommonOption) (Maybe LoopConfig)`**: Play the audio and loop it. The stream stays alive until you stop it with `SOMStopAudio`. The optional `LoopConfig` restricts the loop region (e.g., loop between `0.5s` and `10s` of a longer track for gapless intro+loop audio). `LoopConfig` is defined in [elm-audio](https://package.elm-lang.org/packages/MartinSStewart/elm-audio/latest/Audio#LoopConfig). Pass `Nothing` to loop the full track.

### `AudioCommonOption`

```elm
{-| Audio common options.

  - rate refers to the playing speed of the audio. For example, setting rate to 2 will make Messenger play the music at 2x Speed.
  - start is the starting point where messenger starts to play music. It is a Duration value, and can be transferred from float by Duration.seconds

Example: AudioCommonOption 1.5 <| Duration.seconds 30 -- The audio will be played at 1.5x speed and start from 30.0s.

-}
type alias AudioCommonOption =
    { rate : Float
    , start : Duration
    }
```

**Fields:**

- `rate`: playback speed multiplier. `1.0` = normal, `2.0` = double-speed (also doubles pitch since this is a raw time-scale). `0.5` = half-speed.
- `start`: offset into the audio track to begin playback. Use `Duration.seconds n` or `Duration.milliseconds n`.

Pass `Nothing` in place of `AudioCommonOption` for defaults (1× speed, start at 0).

## `AudioTarget`

In `SOMStopAudio` and `SOMTransformAudio`, the target type is defined by:

```elm
{-| The type used to specify the target of the AudioOptions, for example in SOMStopAudio.

  - AllAudio sets the target to be all of the audios.
  - AudioChannel sets the target to be a specific channel, which is determined by the Int following it.
  - AudioName sets the target to be a specific audio piece by stating the Channel(Int) and the name(String) of the audio piece.

-}
type AudioTarget
    = AllAudio
    | AudioChannel Int
    | AudioName Int String
```

**Variants:**

- **`AllAudio`**: every playing stream on every channel. Typical use: "stop all audio on game over".
- **`AudioChannel n`**: every stream on channel `n`. Typical use: if channel `0` is your music channel and `1+` is SFX, `AudioChannel 0` stops all music without affecting SFX.
- **`AudioName n name`**: only the stream with `name` on channel `n`. Typical use: stop a specific looping effect while other audio on the same channel continues.

## Audio Playing Examples

To play an audio named "bg" (the name is what you defined in `allAudio`) once, you could emit the following SOM call:

```elm
SOMPlayAudio 0 "bg" <| AOnce Nothing
```

To play it in loop mode:

```elm
SOMPlayAudio 0 "bg" <| ALoop Nothing Nothing
```

To stop it:

```elm
SOMStopAudio <| AudioName 0 "bg"
```

To play a sound effect on a unique channel without conflicting with anything else:

```elm
import Messenger.Audio.Audio exposing (newAudioChannel)

let
    ch = newAudioChannel env.globalData.internalData
in
( data
, [ Parent <| SOMMsg <| SOMPlayAudio ch "explosion" (AOnce Nothing) ]
, ( env, False )
)
```
