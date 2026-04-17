---
sidebar_position: 2
---

# Basic Model

Basically the component type is inherited from the general model as follows:

```elm
type alias ConcreteUserComponent data cdata userdata tar msg bdata scenemsg =
    ConcreteGeneralModel data (Env cdata userdata) UserEvent tar msg ( Renderable, Int ) bdata (SceneOutputMsg scenemsg userdata)
type alias AbstractComponent cdata userdata tar msg bdata scenemsg =
    AbstractGeneralModel (Env cdata userdata) UserEvent tar msg ( Renderable, Int ) bdata (SceneOutputMsg scenemsg userdata)
```

So for a single component, it works just like the general model.

The parameter `data` represents the data type specific to this component type. It is unique and can be freely defined by the user. `bdata`, which stands for **Base Data**, represents the type that is shared among all component types in a set.

Note that common data is shared among all components, so every component can view or modify the single copy of the common data. In contrast, base data is data that every component instance has, but only the type is shared.

For instance, in a platform game, common data may include gravity while base data may include position and velocity. As the value of gravity is same for all components but each component instance can have different values for position and velocity.

The `render` type is aliased to `(Renderable, Int)`. The second entry is the [z-index](https://developer.mozilla.org/en-US/docs/Web/CSS/z-index) property of the component. Each component may have different z-index value.

:::note
It is important understand the concept of _abstract_ and _concrete_ mentioned in [General Model](../intro/model.md#general-model) part when working with components. 

Users must manually manage several lists of components in _abstract type_, while maintaining the logic of different component types separately at the _concrete level_. The lists themselves represent the component instances. 

A good understanding of these relationships will help users use components more effectively.
:::

## Component API Reference

These helper functions live in `Messenger.Component.Component`. Most are wired up by the Messenger CLI template automatically, but understanding them lets you customize the component pipeline.

### `genComponent`

```elm
genComponent : ConcreteUserComponent data cdata userdata tar msg bdata scenemsg
            -> ComponentStorage cdata userdata tar msg bdata scenemsg
```

Convert a concrete component (the record you write in `Model.elm`) into a storable form.

**Parameters:**

- `ConcreteUserComponent ...`: The record containing `{ init, update, updaterec, view, matcher }` that you define in your component's `Model.elm`.

**Returns:**

- A `ComponentStorage` = `msg -> Env cdata userdata -> AbstractComponent ...`. Feed it an init message and an environment to get an `AbstractComponent` instance that can be stored in a list.

**Usage:**

The CLI template defines `component = genComponent concreteData`. You call `component initMsg env` from a layer's `init` to create an instance.

### `updateComponents`

```elm
updateComponents : Env cdata userdata -> UserEvent
                -> List (AbstractComponent ...)
                -> ( List (AbstractComponent ...)
                   , List (MMsgBase msg scenemsg userdata)
                   , ( Env cdata userdata, Bool )
                   )
```

Broadcast a `UserEvent` (e.g., `Tick`, `MouseDown`) to every component in the list and collect their outgoing `Parent` messages.

**Parameters:**

- `Env cdata userdata`: current environment
- `UserEvent`: the event to dispatch (typically passed through from the enclosing layer's `update`)
- `List (AbstractComponent ...)`: the list of components to update

**Returns a triple:**

1. The updated component list.
2. `List (MMsgBase msg scenemsg userdata)` — all `Parent` messages (both `SOMMsg` and `OtherMsg`) that bubbled up from components. Pass this to `handleComponentMsgs` in the layer.
3. `( Env, Bool )` — possibly-updated environment and a "block" flag. If any component returns `block = True`, the `Bool` here is `True` and subsequent components in the list are skipped for this event.

**Notes:**

- Inside `updateComponents`, any `Other (tar, msg)` message a component emits is routed to matching sibling components via their `updaterec` function (handled recursively). Only `Parent` messages are returned to the caller.
- Components are processed in **reverse order of the list**. Combined with the rendering order (first-of-list rendered first), this means the component drawn on top is updated first — natural for mouse click handling with block indicators.

### `updateComponentsWithBlock`

```elm
updateComponentsWithBlock : Env cdata userdata -> UserEvent -> Bool
                         -> List (AbstractComponent ...)
                         -> ( List (AbstractComponent ...)
                            , List (MMsgBase msg scenemsg userdata)
                            , ( Env cdata userdata, Bool )
                            )
```

Same as `updateComponents`, but skips the entire update if the third `Bool` argument is `True` (i.e., a previous step already blocked the event).

**When to use:**

In the Five-Step update pattern with multiple component groups, pass the `block` from the previous group so downstream groups also get skipped when an earlier group consumed the event.

### `updateComponentsWithTarget`

```elm
updateComponentsWithTarget : Env cdata userdata -> List ( tar, msg )
                          -> List (AbstractComponent ...)
                          -> ( List (AbstractComponent ...)
                             , List (MMsgBase msg scenemsg userdata)
                             , Env cdata userdata
                             )
```

Deliver a list of `(target, msg)` pairs to components whose `matcher` matches, invoking their `updaterec` functions.

**Parameters:**

- `List (tar, msg)`: Messages to deliver. Each pair is routed to every component whose `matcher data bdata t == True`.

**When to use:**

Step 4 of the [Five-Step Updating](../advanced/comp.md#five-step-updating-to-manage-components) pattern — after you've computed targeted messages (e.g., collision results) in a distributor, deliver them using this.

### `viewComponents`

```elm
viewComponents : Env cdata userdata -> List (AbstractComponent ...) -> Renderable
```

Render a single list of components into one `Renderable`, respecting z-index.

**Behavior:**

- Calls each component's `view` function to get `(Renderable, Int)` pairs.
- Sorts by z-index ascending (smaller z rendered first, larger z on top).
- Wraps in a `group []` with no effects.

### `genComponentsRenderList` / `viewComponentsRenderList`

```elm
genComponentsRenderList : Env cdata userdata -> List (AbstractComponent ...) -> List (Renderable, Int)
viewComponentsRenderList : List (Renderable, Int) -> Renderable
```

The two halves of `viewComponents`. Use these when you have **multiple component lists** and want them all to participate in the same z-ordering:

```elm
view env data =
    viewComponentsRenderList
        ( genComponentsRenderList env data.componentsA
          ++ genComponentsRenderList env data.componentsB
        )
```

This ensures a component in group A with z=5 is rendered on top of a component in group B with z=3.