---
sidebar_position: 2
---

# Messenger Modules

There are several modules (sub-projects) within the Messenger project. All development of Messenger is on GitHub:

- [Messenger CLI](https://github.com/elm-messenger/Messenger): A handy CLI to create games rapidly
- [Messenger core](https://github.com/elm-messenger/messenger-core): Core Messenger library
- [Messenger extra](https://github.com/elm-messenger/messenger-extra): Extra Messenger library with experimental features
- [Messenger templates](https://github.com/elm-messenger/messenger-templates): Templates to use the Messenger library, used in the Messenger CLI
- [Elm REGL](https://github.com/elm-messenger/elm-regl): Rendering backend

:::note
This doc is compatible with core `17.1.3`, elm-regl `10.0.0`, extra `5.1.1`, templates and CLI `0.6.0`.
:::

## Update Messenger

If you are using a messenger version that is not listed here, you may update your messenger and your messenger project with the following steps:

**Install latest Messenger CLI**

```bash
pipx install -i https://pypi.python.org/simple elm-messenger>=0.6.0
```

**Remove `.messenger` in your messenger project**

```bash
cd <your project directory with .messenger>
rm -rf .messenger
```

**Upgrade Messenger libraries**

Edit your `elm.json`, change the following packages to the latest version:

```json
"linsyking/elm-regl": "10.0.0",
"linsyking/messenger-core": "17.1.3"
```

Then run `make`!

## Extra Library Utilities

The `messenger-extra` package ships a handful of standalone utility modules beyond the experimental GC/Portable/VSR features.

### RNG (`Messenger.Misc.RNG`)

Lightweight wrappers around `elm/random` that skip `Random.Seed` plumbing. Both functions derive a seed from an `Int` (typically the current tick / frame count) and immediately step the generator.

#### `genRandomInt`

```elm
genRandomInt : Int -> ( Int, Int ) -> Int
```

Generate a single random `Int` in the inclusive range `[a, b]`.

**Parameters:**

- `Int`: The seed. Pass `env.globalData.currentTimeStamp |> floor` or `env.globalData.globalStartFrame` for per-frame variation.
- `(Int, Int)`: The lower and upper bounds (inclusive).

**Example:**

```elm
import Messenger.Misc.RNG exposing (genRandomInt)

let
    seed = floor env.globalData.currentTimeStamp
    damage = genRandomInt seed ( 5, 10 )  -- random int 5..10
in
...
```

#### `genRandomListInt`

```elm
genRandomListInt : Int -> Int -> ( Int, Int ) -> List Int
```

Generate a list of `n` random `Int`s in `[a, b]`.

**Parameters:**

- `Int` (seed): the same kind of seed as above.
- `Int` (length): how many numbers to generate.
- `(Int, Int)`: bounds.

**Example:**

```elm
genRandomListInt (floor env.globalData.currentTimeStamp) 10 ( 0, 100 )
-- -> [ 42, 7, 91, 33, 15, 68, 4, 50, 80, 23 ] (deterministic per seed)
```

:::warning
Both functions seed and step in one call, so calling them with the same seed twice gives the **same** result. For multiple unrelated random values in the same frame, vary the seed (e.g., `seed`, `seed + 1`, `seed + 2`) or use `elm/random` directly for proper seed threading.
:::

### Key codes (`Messenger.Misc.KeyCode`)

Named constants for common keyboard `keyCode` values and mouse buttons — see [Keyboard Event](../event/keyboard.md) for the full table.
