---
sidebar_position: 7
---

# Portable Components

:::warning
This feature is highly experimental. To use portable components, you need to add `messenger-extra` to your dependencies.
:::

:::tip Architecture
Portable Components live in the **User Code zone** of the [Runtime Architecture diagram](../intro/architecture.md#1-user-code-zone). They are user components with restricted inputs (no `cdata`, no `bdata`) and explicit codecs, which makes them reusable across scenes and publishable as libraries.
:::

In brief, portable components are sets of interfaces that can be transformed automatically into user components. Portable components aim to provide more flexibilities on components.

The characteristics of portable components include:

- Users can use portable components across scenes and even across projects.
- Portable components could be written in a library.
- They do not have the base data.
- They cannot get the common data.
- Users need to set the `Msg` and `Target` type for every portable component.
- Users who use portable components need to provide a codec to transform the messages and targets.

:::warning
Portable components are only useful when you are designing a component applicable to many different scenes (e.g. UI element). However, if your component is tightly connected to the scene (in most cases), please use scene prototype discussed in [Scene Prototype](../sproto). It allows you to reuse scene and components. Think carefully whether you really need portable components before using it.
:::

Specifically, you need to provide codecs with the following types:

```elm
type alias PortableMsgCodec specificmsg generalmsg =
    { encode : generalmsg -> specificmsg
    , decode : specificmsg -> generalmsg
    }
type alias PortableTarCodec specifictar generaltar =
    { encode : generaltar -> specifictar
    , decode : specifictar -> generaltar
    }
```

![](/img/comp2.jpg)

After that, users can use the function below to generate user components from portable ones:

```elm
translatePortableComponent : ConcretePortableComponent data userdata tar msg scenemsg -> PortableTarCodec tar gtar -> PortableMsgCodec msg gmsg -> bdata -> Int -> ConcreteUserComponent data cdata userdata gtar gmsg bdata scenemsg
```

Currently, portable components are experimental, so users need to handle portable components manually.

## Example: Buttons

First, define a portable component in `src/PortableComponents/Button/Model.elm`, where the "button" has its own special `Data`, `Target`, and `Msg`. Now we want to make it into a user component held by a layer.

:::note
There is no CLI command for users to directly generate a portable component.
:::

```elm
type Msg
    = InitData (Maybe Data)
    | Pressed

type Target
    = Other
    | Me
```

For this purpose, we create a function to transform "button" to a user component in `Scenes/Home/Components/Button.elm` with basics defined in `Scenes/Home/Components/ComponentBase.elm`. The `ComponentMsg` and `ComponentTarget` are defined as below:

```elm
type ComponentMsg
    = ButtonInit Button.Data
    | ButtonPressed String
    | NullComponentMsg

type alias ComponentTarget =
    String
```

Then, in `Scenes/Home/Components/Button.elm`, we define the component generator by:

```elm
component : Int -> ComponentTarget -> PortableComponentStorage SceneCommonData UserData ComponentTarget ComponentMsg BaseData SceneMsg
component zindex gtar =
    let
        targetCodec : PortableTarCodec Button.Target ComponentTarget
        targetCodec =
            { encode = \_ -> Button.Other
            , decode = \_ -> gtar
            }

        msgCodec : PortableMsgCodec Button.Msg ComponentMsg
        msgCodec =
            { encode =
                \msg ->
                    case msg of
                        ButtonInit data ->
                            Button.InitData (Just data)

                        _ ->
                            Button.InitData Nothing
            , decode =
                \msg ->
                    case msg of
                        Button.InitData _ ->
                            NullComponentMsg

                        Button.Pressed ->
                            ButtonPressed gtar
            }
    in
    genPortableComponent Button.componentcon targetCodec msgCodec () zindex
```

Note that `gtar` is used to initialize the component, and `zindex` is the z-index property of the created component.

Now the portable component `button` can be used as normal user components in the layer.

## Use with User Components

To validate that the portable component type has been successfully transformed into user components, users can add a sample component.

Use the component in the User Component part and simply modify it. To make things easy, remove the id and the update logic. 

When clicking the button, the rectangle is expected to turn yellow. But the logic of changing color doesn't need to be added in the `update` function of the button:

```elm
MouseDown 0 pos ->
    if judgeMouseRect pos data.pos data.size then
        ( data, [ Other ( OtherC, Pressed ) ], ( env, True ) )
    
    else
        ( data, [], ( env, False ) )
```

Instead, it should be added in the codec in `Components/Button.elm`, where the translator is stored. More specifically, to make the buttons more general, users can determine what message they should pass when initializing every single one of them:

```elm
component : Int -> ComponentTarget -> ComponentMsg -> PortableComponentStorage SceneCommonData UserData ComponentTarget ComponentMsg BaseData SceneMsg
component zindex gtar gmsg =
    let
        ...
        msgCodec : PortableMsgCodec Button.Msg ComponentMsg
        msgCodec =
            ...
            decode = 
                ...
                Button.Pressed ->
                    gmsg
            ...
    in
    genPortableComponent Button.componentcon targetCodec msgCodec () zindex
```

Then initialize two buttons and a rectangle in one list in the layer:

```elm
init : LayerInit SceneCommonData UserData LayerMsg Data
init env initMsg =
    Data
        [ Button.component 1 "Rect" (RectMsg yellow) (ButtonInit <| ButtonConfig.Data ( 0, 0 ) ( 100, 100 ) "Button 1") env
        , Button.component 1 "Rect" (RectMsg orange) (ButtonInit <| ButtonConfig.Data ( 300, 300 ) ( 100, 100 ) "Button 2") env
        , Rect.component ( RectInit <| RectMsg.Init 200 500 200 200 red ) env
        ]
```

Now the requirement is simply implemented since every specific button message `Other OtherC Pressed` will be decoded as `Other ( "Rect", RectMsg yellow )`.

Find the detailed example [here](https://github.com/elm-messenger/messenger-examples/tree/main/deprecated/portable-components).

## Portable Component API Reference

### `ConcretePortableComponent`

```elm
type alias ConcretePortableComponent data userdata tar msg scenemsg =
    { init : PortableComponentInit userdata msg data
    , update : PortableComponentUpdate data userdata tar msg scenemsg
    , updaterec : PortableComponentUpdateRec data userdata tar msg scenemsg
    , view : PortableComponentView userdata data
    , matcher : Matcher data tar
    }
```

The concrete record you fill in for a portable component. Note two differences from `ConcreteUserComponent`:

1. There is no `bdata` (base data) — portable components are completely self-contained per instance.
2. The environment type is always `Env () userdata` — portable components cannot read scene common data.
3. `view` returns just `Renderable`, not `(Renderable, Int)` — z-index is supplied at translation time.

### `translatePortableComponent`

```elm
translatePortableComponent
    : ConcretePortableComponent data userdata tar msg scenemsg
    -> PortableTarCodec tar gtar
    -> PortableMsgCodec msg gmsg
    -> bdata              -- empty base data to inject
    -> Int                -- z-index
    -> ConcreteUserComponent data cdata userdata gtar gmsg bdata scenemsg
```

Convert a portable component into a user component by providing:

1. **Target codec**: bidirectional converter between the portable target type `tar` and your scene's general target type `gtar`.
2. **Message codec**: similar converter for messages.
3. **Empty `bdata`**: any value of your scene's base data type, used when initializing the component. Since portable components don't touch `bdata`, the value is just a placeholder.
4. **Z-index**: integer layer order; used whenever the portable view is wrapped.

### `genPortableComponent`

```elm
genPortableComponent
    : ConcretePortableComponent data userdata tar msg scenemsg
    -> PortableTarCodec tar gtar
    -> PortableMsgCodec msg gmsg
    -> bdata
    -> Int
    -> PortableComponentStorage cdata userdata gtar gmsg bdata scenemsg
```

Convenience wrapper around `translatePortableComponent` + `abstract` — returns a `PortableComponentStorage` (a `msg -> Env cdata userdata -> AbstractComponent ...`) ready to call with an init message and env, just like a regular `genComponent`.

### `PortableMsgCodec` and `PortableTarCodec`

```elm
type alias PortableMsgCodec specificmsg generalmsg =
    { encode : generalmsg -> specificmsg
    , decode : specificmsg -> generalmsg
    }

type alias PortableTarCodec specifictar generaltar =
    { encode : generaltar -> specifictar
    , decode : specifictar -> generaltar
    }
```

- **`encode`** goes from the outer general type → the portable component's own type. Called when messages flow **into** the portable component (messages from siblings, init).
- **`decode`** goes from the portable type → the outer general type. Called when the portable component emits messages **out** to its sibling components or parent layer.

Because a portable component may have no direct mapping for every outer message (e.g., messages for other component types), you typically return a "null" specific message when encoding unrelated values, and a null general message when decoding.

## Init-Update Component (`Messenger.Component.InitUpdateComponent`)

:::warning
This is an experimental feature of `messenger-extra` for components that need a one-shot "first update" after initialization.
:::

A regular component's `init` builds its data from the init message and environment, but cannot inspect the environment's `event` or peers. Sometimes you want the very first `update` call to run different logic — for example, to register with a scene manager after peers exist. The IU Component provides a separate `initUpdate` function for this.

### `ConcreteIUComponent`

```elm
type alias ConcreteIUComponent cdata data userdata tar msg bdata scenemsg =
    { init : ComponentInit cdata userdata msg data bdata
    , initUpdate : ComponentUpdate cdata data userdata scenemsg tar msg bdata
    , update : ComponentUpdate cdata data userdata scenemsg tar msg bdata
    , updaterec : ComponentUpdateRec cdata data userdata scenemsg tar msg bdata
    , view : ComponentView cdata userdata data bdata
    , matcher : ComponentMatcher data bdata tar
    }
```

Same as `ConcreteUserComponent` plus one extra field:

- **`initUpdate`**: Runs **once**, on the very first `update` call, instead of `update`. Subsequent calls use `update`.

### `genIUComponent`

```elm
genIUComponent : ConcreteIUComponent ... -> ComponentStorage ...
```

Generate a storage from an IU component. Internally wraps the data with a `Bool` flag tracking whether `initUpdate` has run, then delegates to the normal component abstraction.

Users can even make different translators for the same portable component type to implement different usages. And the same type of portable component can be used in different scenes by setting translators for every scene. See more usages about portable components in [Component Group](../advanced/comp#component-group).
