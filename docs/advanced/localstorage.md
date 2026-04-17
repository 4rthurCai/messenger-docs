---
sidebar_position: 1
---

# LocalStorage

:::tip Architecture
Local storage writes are triggered by the `SOMSaveGlobalData` SOM and carried out by the core's [SOMHandler](../intro/architecture.md#somhandler), which invokes the `encode` half of your `globalDataCodec` (from `MainConfig.elm`) and sends the resulting string to JS via the `ports.sendInfo` port — one of the [Side Effects](../intro/architecture.md#side-effects) of the runtime.
:::

[Local storage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) is a mechanism to store data in the browser. It allows the game to save data locally.

In Messenger, local storage content is defined by a `String`. When users need to save something to local storage, they need to first serialize it (for example, use `Json`).

Users can read or write to local storage by editing `globalData.userdata` and the data type in local storage is defined in `Lib/UserData.elm`. However, not all things in `UserData` are needed to store to local storage.

Users will need to implement the `globalDataCodec` in `MainConfig.elm`, which provides `encode` and `decode` functions. They act as a serializer and deserializer for global data.

The codec type is:

```elm
globalDataCodec :
    { encode : UserViewGlobalData userdata -> String
    , decode : String -> UserViewGlobalData userdata
    }
```

`decode` is called when the game starts. It receives the raw local storage string and should return the initial `UserViewGlobalData`.

`encode` is called when the user wants to save the global data (emitted by a `SOMSaveGlobalData` message). It receives the current `UserViewGlobalData` and should return a string to store.

`UserViewGlobalData` is a subset of `GlobalData` that excludes Messenger internal data. It contains `sceneStartTime`, `globalStartTime`, `sceneStartFrame`, `globalStartFrame`, `camera`, `volume`, `extraHTML`, `canvasAttributes`, and `userData`.

:::tip
Also see [tetris](https://github.com/elm-messenger/messenger-core/tree/main/test/src/Scenes/Tetris) example to learn how to use localStorage in Messenger. The userdata is defined at [UserData.elm](https://github.com/elm-messenger/messenger-core/blob/main/test/src/Lib/UserData.elm).
:::