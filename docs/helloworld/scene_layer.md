---
sidebar_position: 2
---

# Scenes and Layers

:::tip Architecture
Scenes and Layers live in the **User Code zone** of the [Runtime Architecture diagram](../intro/architecture.md#1-user-code-zone). Scenes receive `UserEvent` + `GlobalData` from the core's dispatcher, emit `SceneOutputMsg` and `Renderable` back, and participate in cross-layer message passing within the blue-dashed Scene zone.
:::

## Scenes

A scene is a period of time in the game. Users could interact with the users and even implement the whole logic in one scene.

Every scene has its own common data, message types that share among all layers or components in the scene.

Usually when we design games we need at least three scenes:

- Starting scene
- Game level
- Ending scene

Each scene has completely different data and effects so it is useful to have different scenes.

:::tip
If there are more game levels and all of them are similar, [scene prototype](../sproto) is the best choice.
:::

### Raw Scene

There are two builtin types of scene: _raw scene_ and _layered scene_.

A raw scene, as the name suggests, is literally a scene with no layers and no components (you could add them afterwards).

```elm
type alias Data =
    {}

init : RawSceneInit Data UserData SceneMsg
init env msg =
    {}

update : RawSceneUpdate Data UserData SceneMsg
update env msg data =
    ( data, [], env )

view : RawSceneView UserData Data
view env data =
    P.empty
```

To define the model of a raw scene, users only need to specify the data and three main functions (`init`, `update` and `view`).

### Layered Scene

A layered scene is a raw scene with layers as its data. Layers could help users separate logic from different components.
The rule of thumb is to divide a scene into several **independent** (or at least mostly independent) parts. For example, the game objects have little to do with the settings panel. They have mostly independent logic.

Messenger will generate a layered scene model like this:

```elm
commonDataInit : Env () UserData -> Maybe SceneMsg -> SceneCommonData
commonDataInit _ _ =
    {}

init : LayeredSceneInit SceneCommonData UserData LayerTarget LayerMsg SceneMsg
init env msg =
    let
        cd =
            commonDataInit env msg

        envcd =
            addCommonData cd env
    in
    { renderSettings = []
    , commonData = cd
    , layers =
        []
    }

settings : LayeredSceneEffectFunc SceneCommonData UserData LayerTarget LayerMsg SceneMsg
settings _ _ _ =
    []
```

The main configuration here is the `layer` field in the `init` function. We will see how to add a layer to a scene later.

### Scene API Reference

Four helpers live in the scene modules. All return a `SceneStorage` value that you register in `AllScenes.elm`.

#### `genRawScene`

```elm
genRawScene : MConcreteScene data userdata scenemsg -> SceneStorage userdata scenemsg
```

Turn a concrete raw scene record (`{ init, update, view }`) into a storable `SceneStorage`. Used in the template's `scene = genRawScene concreteRawScene`.

**When to use:** Any scene where you don't want the layer abstraction — splash screens, menus with simple state, or scenes that directly drive their own rendering.

#### `genLayeredScene`

```elm
genLayeredScene : LayeredSceneInit cdata userdata tar msg scenemsg
              -> LayeredSceneEffectFunc cdata userdata tar msg scenemsg
              -> SceneStorage userdata scenemsg
```

Turn a layered scene definition into a `SceneStorage`. Takes two functions:

- **`init`** (`LayeredSceneInit`): `Env () userdata -> Maybe scenemsg -> LayeredSceneData ...`. Builds the initial scene data, including the `commonData` and the list of `layers`. The `Maybe scenemsg` is the optional init message passed by `SOMChangeScene`.
- **`settingsFunc`** (`LayeredSceneEffectFunc`): `Env () userdata -> UserEvent -> LayeredSceneData ... -> List Effect`. Called every update to compute the list of `Effect`s to apply when rendering all layers together. Pass `\_ _ _ -> []` if you don't need any effects.

**Returned scene behavior:**

Each update: distributes the event to every layer (`updateObjects`), collects `SOMMsg`s, and updates `commonData` from any layer that modifies it.

Each render: calls each layer's `view`, groups them into one `Renderable` with the effects from `settingsFunc`.

#### `initCompose` (layered)

```elm
initCompose : LayeredSceneProtoInit cdata userdata tar msg scenemsg idata
           -> LayeredSceneLevelInit userdata scenemsg idata
           -> LayeredSceneInit cdata userdata tar msg scenemsg
```

Compose a scene prototype's init (shared logic for all levels) with a level-specific init that provides `idata`. Used in the sceneproto-generated level templates.

The level init returns `Maybe idata`, which is then fed into the proto's init to build the full scene data. See [Scene Prototype](../sproto/sproto.md).

#### `initCompose` (raw)

Same idea for raw scenes:

```elm
initCompose : RawSceneProtoInit data userdata idata
           -> RawSceneProtoLevelInit userdata scenemsg idata
           -> RawSceneInit data userdata scenemsg
```

#### Low-level scene helpers (`Messenger.Scene.Scene`)

These are rarely needed in user code — the `genRawScene`/`genLayeredScene` helpers call them internally — but are useful when building custom scene implementations or advanced global components.

##### `abstract`

```elm
abstract : ConcreteScene data env event ren scenemsg userdata
        -> Maybe scenemsg -> env
        -> AbstractScene env event ren scenemsg userdata
```

Seal a concrete scene record into an `AbstractScene` by invoking its `init` with the given init message and env. (Scene version of the general-model `abstract`.)

##### `unroll`

```elm
unroll : AbstractScene env event ren scenemsg userdata
      -> UnrolledAbstractScene env event ren scenemsg userdata
```

Open an `AbstractScene` to access its `update` and `view` functions directly. Used by the VSR (Virtual Scene Runner) to drive a scene manually.

##### `updateResultRemap`

```elm
updateResultRemap
    : ( ( List (SceneOutputMsg scenemsg userdata), env )
      -> ( List (SceneOutputMsg scenemsg userdata), env )
      )
    -> AbstractScene env event ren scenemsg userdata
    -> AbstractScene env event ren scenemsg userdata
```

Wrap an `AbstractScene` so its `update` return value is post-processed — used by the Transition GC to filter out `SOMChangeScene` / `SOMLoadGC` from the old scene during transitions.

#### Scene Loader (`Messenger.Scene.Loader`)

##### `existScene`

```elm
existScene : String -> AllScenes userdata scenemsg -> Bool
```

Check whether a scene name is registered in the `AllScenes` dictionary. Useful before emitting a `SOMChangeScene` to avoid silent failures.

**Example:**

```elm
import Messenger.Scene.Loader exposing (existScene)
import Scenes.AllScenes exposing (allScenes)

if existScene "BossLevel" allScenes then
    ...
```

##### `loadSceneByName`

```elm
loadSceneByName : String
              -> AllScenes userdata scenemsg
              -> Maybe scenemsg
              -> Model userdata scenemsg
              -> Model userdata scenemsg
```

Replace the currently running scene in a `Model` with a freshly-initialized scene of the given name. Internal — used by the core when handling `SOMChangeScene`. You don't call this in user code; instead emit the SOM.

#### Main Program (`Messenger.UI`)

##### `genMain`

```elm
genMain : Input userdata scenemsg -> Output userdata scenemsg
```

Where `Output` is a `Program Flags (Audio.Model WorldEvent (Model userdata scenemsg)) (Audio.Msg WorldEvent)`.

Generate the top-level Elm program from a configured `Input` record (containing `userConfig`, `globalComponents`, and `allScenes`). Used as the `main` value in `Main.elm`; the CLI template wires this up for you.

## Layers

Messenger will generate a template for layer like this:

```elm
type alias Data =
    {}

init : LayerInit SceneCommonData UserData LayerMsg Data
init env initMsg =
    {}

update : LayerUpdate SceneCommonData UserData LayerTarget LayerMsg SceneMsg Data
update env evt data =
    ( data, [], ( env, False ) )

updaterec : LayerUpdateRec SceneCommonData UserData LayerTarget LayerMsg SceneMsg Data
updaterec env msg data =
    ( data, [], env )

view : LayerView SceneCommonData UserData Data
view env data =
    P.empty
```

This is very similar to the raw scene except that the `update` function returns an additional boolean value which is a `block` value.
See [event](../event) to learn how to use it.

Later in the tutorials users will learn the components. A layer may contain many components just like a scene may contain many layers. When users decide to use layers with components, the generated model will be slightly rivised to make it easier for users to manage components.

Users may need to handle `Parent` messages from components in a layer. Messenger provides a handy function `handleComponentMsgs` which is defined in `Messenger.Layer.Layer`, to help users handle those messages. Users need to provide a `MsgBase` handler, for example:

```elm
handleComponentMsg : Handler Data SceneCommonData UserData Target LayerMsg SceneMsg ComponentMsg
handleComponentMsg env compmsg data =
    case compmsg of
        SOMMsg som ->
            ( data, [ Parent <| SOMMsg som ], env )

        OtherMsg _ ->
            ( data, [], env )

        _ ->
            ( data, [], env )
```

Then users can combine it with `updateComponents` to define the `update` function in layers (provided in the Messenger template):

```elm
update : LayerUpdate SceneCommonData UserData LayerTarget LayerMsg SceneMsg Data
update env evt data =
    let
        ( comps1, msgs1, ( env1, block1 ) ) =
            updateComponents env evt data.components

        ( data1, msgs2, env2 ) =
            handleComponentMsgs env1 msgs1 { data | components = comps1 } [] handleComponentMsg
    in
    ( data1, msgs2, ( env2, block1 ) )
```

### `handleComponentMsgs`

```elm
handleComponentMsgs : Env cdata userdata
                   -> List (MMsgBase cmsg scenemsg userdata)
                   -> data
                   -> List (MMsg tar msg scenemsg userdata)
                   -> Handler data cdata userdata tar msg scenemsg cmsg
                   -> ( data, List (MMsg tar msg scenemsg userdata), Env cdata userdata )
```

Fold a list of component-bubbled `Parent` messages through a user-defined `Handler`, accumulating layer data changes and any new layer-level messages.

**Parameters:**

- `Env cdata userdata`: the starting environment
- `List (MMsgBase cmsg scenemsg userdata)`: the messages returned by `updateComponents` (components' `Parent` messages)
- `data`: the layer data at the start of handling
- `List (MMsg tar msg scenemsg userdata)`: previously collected layer messages to prepend
- `Handler`: a user-written function of type `Env -> MMsgBase cmsg scenemsg userdata -> data -> ( data, List (MMsg ...), Env )` that processes one message at a time

**Behavior:**

Calls your `handler` once per component message, threading `data`, the env, and an accumulated message list. `SOMMsg` values typically get re-forwarded to the scene as `Parent (SOMMsg ...)`, while `OtherMsg` values can be intercepted and translated into layer state changes or new layer messages.

**Note:**

For several component message types (e.g. when you have multiple component groups), call `handleComponentMsgs` repeatedly — once per group, with a different handler each time if needed.

### `genLayer`

```elm
genLayer : ConcreteLayer data cdata userdata tar msg scenemsg
        -> LayerStorage cdata userdata tar msg scenemsg
```

Convert a concrete layer (the record you write in the layer's `Model.elm`) into a storable form.

**Returns:**

A function of type `msg -> Env cdata userdata -> AbstractLayer ...`. The template defines `layer = genLayer concreteLayer` so you can call `layer initMsg envcd` in the scene's `init` to add a layer to the scene.

:::tip
At this stage, components are not necessarily required, so don’t worry if this seems confusing. The interaction between layers and components will be explained in detail in later chapters.
:::

## Hello World

Now, create a new layered scene and add a layer in that scene:

```bash
# Open our project directory
cd helloworld
# Create a new scene
messenger scene Home
# Create a new layer called MainLayer
messenger layer Home MainLayer
```

:::note
If the scene name is not "Home", change the scene name in `initScene` in `MainConfig.elm` (which defines which scene to start), as it is set to "Home" by default.
:::

:::note
It is fine to use lowercase letters like `home` and `mainLayer`. The Messenger CLI will automatically convert these to appropriate names.
:::

:::tip
By default, a scene is a `LayeredScene`. To create a `RawScene` without any layers, add the `--raw` argument when creating a scene. A raw scene doesn't include `SceneBase.elm` when created. However, if users try to add a component or a layer to a raw scene later, that file will automatically be created.

Similarly, layers are created without the use of components by default. To generate a layer with components, add the `-c` or `--with-component` argument when creating the layer.  If no components exist in the scene, a `Components/` directory containing the `ComponentBase.elm` file will be created automatically.

The functionality of each Elm file created by the template will be explained later.
:::
