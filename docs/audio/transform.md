---
sidebar_position: 3
---

# Audio Transformation

Although users could use `AudioCommonOption` to specify playing rate and starting point, users may want to change some property of the playing stream when it is playing, such as fading effects.

Messenger allows users to transform an audio dynamically.

The definition of the SOM call is:

```elm
SOMTransformAudio AudioTarget (Audio -> Audio)
```

**Parameters:**

- `AudioTarget`: which streams to transform — `AllAudio`, `AudioChannel n`, or `AudioName n name`.
- `(Audio -> Audio)`: a transformation function. Compose the transforms provided by [elm-audio](https://package.elm-lang.org/packages/MartinSStewart/elm-audio/latest/Audio) — `Audio` is an opaque type, and the transforms layer on top of each other.

**Semantics:**

Messenger reapplies the function to every matching playing stream. The transform is **additive** — each `SOMTransformAudio` stacks on top of previous transforms for the same stream. To "reset", stop and replay the audio.

## Common Transformation Functions

These come from the [elm-audio](https://package.elm-lang.org/packages/MartinSStewart/elm-audio/latest/Audio) package. Import `Audio` and use:

### `scaleVolume : Float -> Audio -> Audio`

Multiply the audio volume by a constant factor.

- `1.0` = unchanged
- `0.5` = half volume
- `2.0` = double volume (may clip)
- `0.0` = silence

### `scaleVolumeAt : List (Posix, Float) -> Audio -> Audio`

Animate the volume over time with linear interpolation between keyframes. Each tuple is `(time, volume)`. The stream's audible volume interpolates linearly between surrounding keyframes.

**Use case:** Fade-in/fade-out envelopes, ducking for dialogue, sidechaining.

### `offsetBy : Duration -> Audio -> Audio`

Shift the audio's perceived start time. Useful for delays.

## Example 1: Change the volume of a playing audio

```elm
import Audio

Parent <| SOMMsg <|
    SOMTransformAudio (AudioName 0 "bg") (Audio.scaleVolume 0.5)
```

## Example 2: Fading Effects

Fade the background track from full volume to silence over a 4-second window starting 2 seconds in the future:

```elm
import Audio
import Time

let
    ts =
        env.globalData.currentTimeStamp

    fadeStart =
        Time.millisToPosix <| floor ts + 2000

    fadeEnd =
        Time.millisToPosix <| floor ts + 6000
in
Parent <| SOMMsg <|
    SOMTransformAudio (AudioName 0 "bg")
        (Audio.scaleVolumeAt
            [ ( Time.millisToPosix <| floor ts, 0 )
            , ( fadeStart, 2 )
            , ( fadeEnd, 0 )
            ]
        )
```

The keyframes say: at `ts`, volume 0; at `ts + 2s`, volume 2 (boosted); at `ts + 6s`, volume 0 (silent). Between keyframes the volume interpolates linearly.

:::tip
Transforms are retained on the stream until it is stopped or replaced. If you want a temporary effect, stop the stream after the transform completes, or play a new stream without the transform.
:::
