---
sidebar_position: 7
---

# Texture

Before rendering textures in the game, users need to load the texture asset.

Users could add their texture resource in `src/Lib/Resources.elm`, like:

```elm
allTexture : ResourceDefs
allTexture =
    [ ( "ship", TextureRes "assets/enemy.png" Nothing )
    ]
```

The first element in the tuple is the name of the resource users want to use in the game.
The second element is the texture resource definition.

`TextureRes` takes an image path and texture options.

Usually users could use default texture options (`Nothing`), however, if users are creating pixel art, they should choose a different option (see below).

The texture option is defined by:

```elm
type alias TextureOptions =
    { mag : Maybe TextureMagOption
    , min : Maybe TextureMinOption
    , crop : Maybe ( ( Int, Int ), ( Int, Int ) )
    }

type TextureMagOption
    = MagNearest
    | MagLinear

type TextureMinOption
    = MinNearest
    | MinLinear
    | NearestMipmapNearest
    | LinearMipmapNearest
    | NearestMipmapLinear
    | LinearMipmapLinear
```

Use `Nothing` to use the default value.

:::tip
If users need to use pixel art, use `MagNearest` and `MinNearest`.
:::

`crop` means to crop the image. This is usually used for sprite sheet.

Two tuples are left-top coordinate and (width, height) of the cropped area. The unit is in pixel.

Elm REGL exposes several APIs for users to draw textures.

1. `texture`

Definition:

```elm
texture : ( Float, Float ) -> ( Float, Float ) -> ( Float, Float ) -> ( Float, Float ) -> String -> Renderable
texture ( x1, y1 ) ( x2, y2 ) ( x3, y3 ) ( x4, y4 ) name =
    ...
```

This is the most free but least used API. It allows users to sample the texture on a quad. Not recommended.

2. `rectTexture`

Definition:

```elm
rectTexture : ( Float, Float ) -> ( Float, Float ) -> String -> Renderable
rectTexture ( x, y ) ( w, h ) name =
    ...
```

This is commonly used.

Users could draw a rectangle with texture.

3. `centeredTexture`

Definition:

```elm
centeredTexture : ( Float, Float ) -> ( Float, Float ) -> Float -> String -> Renderable
centeredTexture ( x, y ) ( w, h ) angle name =
    ...
```

Also very common.

Users use the center coordinate, size and angle to draw a texture.


For each of three functions, elm REGL also provides its cropped version:

`textureCropped`, `rectTextureCropped` and `centeredTextureCropped`.

Take `rectTextureCropped` as example:

```elm
centeredTextureCropped : ( Float, Float ) -> ( Float, Float ) -> Float -> ( Float, Float ) -> ( Float, Float ) -> String -> Renderable
centeredTextureCropped ( x, y ) ( w, h ) angle ( cx, cy ) ( cw, ch ) name =
    ...
```

( cx, cy ) are the left-top texture coordinate and ( cw, ch ) are size of the cropped texture in texture coordinate.

Texture coordinates start at $(0,0)$ for the lower left corner of a texture image to $(1,1)$ for the upper right corner of a texture image.

To get the size of the texture, there is a function in `Messenger.Render.Texture`:

```elm
textureDim : InternalData -> String -> ( Int, Int )
```

Messenger also provides a handy function to render texture in `Messenger.Render.Texture`:

```elm
renderSprite : InternalData -> ( Float, Float ) -> ( Float, Float ) -> String -> Renderable
renderSprite gd position size name =
    ...
```

**Parameters:**

- `InternalData`: pass `env.globalData.internalData`. The function needs this to look up the sprite's texture dimensions.
- `( Float, Float )` — `position`: top-left corner of where to draw the sprite, in virtual coordinates.
- `( Float, Float )` — `size`: `(width, height)` in virtual units. Special values for auto-sizing:
  - `(w, 0)` — specify width, height is computed to preserve aspect ratio
  - `(0, h)` — specify height, width is computed to preserve aspect ratio
  - `(0, 0)` — use the raw pixel dimensions of the texture
  - `(w, h)` with both non-zero — stretch/squash to exactly that size
- `String` — `name`: the texture name registered in `allTexture`.

**Returns:** A `Renderable`. If the named texture is not loaded, returns `P.empty` (no-op) rather than crashing.

**Example:**

```elm
-- Draw sprite with native pixel size
renderSprite env.globalData.internalData ( 100, 100 ) ( 0, 0 ) "hero"

-- Scale to 200px wide, preserve aspect ratio
renderSprite env.globalData.internalData ( 100, 100 ) ( 200, 0 ) "hero"
```

### `textureDim`

```elm
textureDim : InternalData -> String -> ( Int, Int )
```

Return the native pixel dimensions `(width, height)` of a loaded texture. Returns `(0, 0)` if the texture is missing or not yet loaded.

**Example:**

```elm
let
    ( w, h ) = textureDim env.globalData.internalData "hero"
    -- w, h are in pixels (the original image dimensions)
in
...
```

## Resource API Reference

These helpers in `Messenger.Resources.Base` deal with resource registration and low-level sprite lookup.

### `ResourceDef`

```elm
type ResourceDef
    = TextureRes String (Maybe REGL.TextureOptions)
    | AudioRes String
    | FontRes String String
    | ProgramRes REGLProgram
```

The four kinds of resources:

- **`TextureRes path options`** — image texture. `path` is relative to the `public/` dir (e.g., `"assets/hero.png"`). `options` configures mag/min filters and cropping; pass `Nothing` for defaults.
- **`AudioRes path`** — audio file (`.mp3`, `.ogg`, `.wav`, etc.).
- **`FontRes pngPath jsonPath`** — MSDF font with its texture atlas (png) and metrics file (json). Both paths are required.
- **`ProgramRes program`** — custom REGL shader program. See [Custom Programs](./custom_programs.md).

### `ResourceDefs`

```elm
type alias ResourceDefs =
    List ( String, ResourceDef )
```

A list of `(name, def)` pairs. This is the type of `allTexture`, `allAudio`, `allFont`, and `allSpriteSheets` in `src/Lib/Resources.elm`. The name is what you reference in render commands.

### `resourceNum`

```elm
resourceNum : ResourceDefs -> Int
```

Return the number of entries in a `ResourceDefs` list. Equivalent to `List.length` — useful only in contexts where the function type is important.

### `saveSprite`

```elm
saveSprite : Dict String Texture -> String -> Texture -> Dict String Texture
```

Insert a loaded `Texture` under a name. Used internally by the core when resources finish loading. Rarely called by user code.

### `igetSprite`

```elm
igetSprite : String -> Dict String Texture -> Maybe Texture
```

Look up a sprite by name. Returns `Nothing` if the texture isn't loaded. Used internally by `renderSprite` and `textureDim`.
