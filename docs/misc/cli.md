---
sidebar_position: 2
---

# Messenger CLI Commands

You can also use `messenger <command> --help` to view help.

## Init

Initialize a Messenger project.

Usage: `messenger init [OPTIONS] NAME`

Arguments:

- `name`: The name of the project
- `--template-repo`, `-t`: Use a customized repository for cloning templates
- `--template-tag`, `-b`: The tag or branch of the repository to clone
- `--auto-commit`, `-g`: Automatically initialize a git repository and commit template codes
- `--use-cdn`: Use jsdelivr CDN for elm-regl JS file
- `--min`: Use minimal regl JS that has no builtin font
- `--current-dir`, `-c`: Create the project in the current directory instead of a new subdirectory

## Scene

Create a scene.

Usage: `messenger scene [OPTIONS] NAME`

Arguments:

- `name`: The name of the scene
- `--raw`: Use raw scene without layers
- `--proto`, `-p`: Create a sceneproto
- `--init`, `-i`: Create an `Init.elm` file

## Layer

Create a layer.

Usage: `messenger layer [OPTIONS] SCENE LAYER`

Arguments:

- `scene`: The name of the scene
- `layer`: The name of the layer
- `--with-component`, `-c`: Use components in this layer
- `--cdir`, `-cd`: Directory of components in the scene (default: `Components`)
- `--proto`, `-p`: Create layer in sceneproto
- `--init`, `-i`: Create an `Init.elm` file

## Level

Create a level from a scene prototype.

Usage: `messenger level SCENEPROTO NAME`

Arguments:

- `sceneproto`: The name of the sceneproto
- `name`: The name of the level

## Component

Create a component.

Usage: `messenger component [OPTIONS] SCENE NAME`

Arguments:

- `scene`: The name of the scene
- `name`: The name of the component
- `--cdir`, `-cd`: Directory to store components (default: `Components`)
- `--proto`, `-p`: Create component in sceneproto
- `--init`, `-i`: Create an `Init.elm` file

## Global Component

Create a global component.

Usage: `messenger gc NAME`

Arguments:

- `name`: The name of the global component

## Remove

Remove a scene or a sceneproto.

Usage: `messenger remove [OPTIONS] TYPE NAME`

Arguments:

- `type`: Either `"scene"` or `"sceneproto"`
- `name`: The name of the scene or sceneproto
- `--rm`: Also remove the source modules on disk
- `--rml`: Remove all levels in the sceneproto

## Sync

Sync your project with the latest templates and dependencies from remote repositories. Updates Elm packages, JavaScript files (`elm-audio.js`, `elm-messenger.js`, `regl.js`), and `elm.json` to match the latest versions.

Usage: `messenger sync [OPTIONS]`

Arguments:

- `--force`, `-f`: Force sync, disable all checks and replace dependencies in `public/` forcibly
- `--template-repo`, `-t`: The new repository to sync from (empty for no change)
- `--template-tag`, `-b`: The new tag or branch to sync from (empty for no change)
- `--list`, `-l`: List the current dependencies version and latest version on remote without making changes

When running without `--list`, the sync command will:

1. Remove the current `.messenger` templates and re-clone them if forced or if templates are out of date
2. Overwrite the JS dependencies in `public/` with the latest templates
3. Update `elm.json` with the latest dependency versions from templates

:::note
Other changes in the latest templates (e.g. `src/` template files) will not be applied automatically. Only JS dependencies and `elm.json` are updated.
:::

## Font

Install custom fonts for use in your Messenger project.

Usage: `messenger font [OPTIONS] FONT1 [FONT2 ...]`

Each `FONT` consists of a font file path followed by optional flags:

- `-n <name>`: Set the font name (default: filename without extension)
- `-i <charset_file>`: Specify a charset file to limit included characters
- `-s <font_size>`: Set the font size (default: 40)

Global option:

- `--range`: Set the distance range for MSDF generation (default: 4)

This command uses `msdf-bmfont` to generate MSDF font textures. Make sure `msdf-bmfont` is installed.

Example:

```bash
# Install a single font
messenger font myfont.ttf -n MyFont -s 48

# Install multiple fonts sharing the same texture
messenger font font1.ttf -n Font1 font2.ttf -n Font2
```

After installation, add the font resource to `allFont` in `src/Lib/Resources.elm`:

```elm
( "MyFont", FontRes "assets/fonts/font_0.png" "assets/fonts/MyFont.json" )
```

See [text rendering](../rendering/text.md) for more details.
