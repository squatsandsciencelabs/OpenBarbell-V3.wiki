## General Information

OpenBarbell is a React Native application with Redux architecture, Thunks and Sagas for side effects, npm package manager, and Jest unit tests. Redux is a unidirectional architecture that utilizes a single store that contains the entire application state. VSCode is recommended for the IDE and Reactotron for debugging.

### Resources:
* [React Native](https://facebook.github.io/react-native/)
* [React Native Github](https://github.com/facebook/react-native)
* [Redux](https://redux.js.org/)
* [Redux Github](https://github.com/reactjs/redux)
* [Sagas](https://redux-saga.js.org/)
* [Sagas Github](https://github.com/redux-saga/redux-saga)
* [Jest](https://facebook.github.io/jest/)
* [VSCode](https://code.visualstudio.com/)
* [VSCode React Native Extension](https://github.com/Microsoft/vscode-react-native)
* [Reactotron](https://github.com/infinitered/reactotron)

## Terminology

| Term | Description|
| --- | --- |
| **Action** | A Redux action that is passed to the Store each time an event happens and triggers everything |
| **Action Creator** | A function that returns an Action. All Action Creators end in Actions.js, for example HistoryActions.js |
| **Store** | The Redux global store which contains the entire state of the application |
| **Screen** | The middleman between the View and the rest of the application. It translates data from the Store into a View's props, and also links Actions to the View's props. All Screens end in Screen.js, so for example WorkoutScreen.js |
| **View** | Renders onto the screen and inherits from Component or PureComponent. This is the only part of the codebase that is React Native. |
| **Reducer** | A Redux reducer that takes the Store, applies the Action to it, and returns the new state. Reducers also essentially define the structure of the Store. See [Data Format](https://github.com/squatsandsciencelabs/OpenBarbell-V3/wiki/OpenBarbell-Data-Storage-Format) for more information |
| **Selector** | Convenience functions that convert data from the Store into concrete values. Also used for sorting, searching, and transforming data |
| **Saga** | A generator function that adds side effects to Actions. See the [redux-saga documentation](https://redux-saga.js.org/) for details |
| **Thunk** | A special Action that can run asynchronous code. Used primarily to pull data from the Store needed to complete the action or the analytics. RARELY used for side effects, which are specifically when it wouldn't work in a Saga due to a technical limitation (IE: background mode) |

## Folder Structure

### Root

| Folder | Description|
| --- | --- |
| \_\_tests\_\_/ | Jest tests |
| android/ | Android native code. Custom code is mostly BlueTooth |
| app/ | React Native and Redux code |
| ios/ | iOS native code. Custom code is mostly BlueTooth |

### app/

| Folder | Description|
| --- | --- |
| app/appearance | Images and stylesheets. Stylesheet is deprecated |
| app/configs | Configuration files for Navigation, Reactotron debugging, and the app itself |
| app/constants/ | Constants used throughout the app |
| app/features/ | Action Creators, Screens, and Views for specific pages in the app such as **History** or **Workout**. Note that the Action Creators may call shared action creators located at **app/redux/shared_actions**, and that Views can use shared features located at **app/shared_features**. Features are generally larger than shared elements |
| app/redux/ | Contains Reducers, Sagas, Selectors, and Shared Actions |
| app/services/ | Services used by Actions, Sagas, and Thunks. Examples include Firebase, API connection, and Bluetooth. |
| app/shared_features/ | Features that are reused in different areas of the app, specifically by feature in the **app/features** folder. An example is the **set_card**, which is used in both Workout and History
| app/utility/ | Contains utility functions, for example Permissions or Data Transforms. |

### app/redux/
| Folder | Description|
| --- | --- |
| app/redux/reducers | Reducers. These are all loaded via **app/redux/reducers/Reducers.js** |
| app/redux/sagas | Sagas. These are all loaded via **app/redux/sagas/Sagas.js** |
| app/redux/selectors | Selectors. These are used primarily by Actions and Screens |
| app/redux/shared_actions | Actions that are used in multiple places in the app. Oftentimes, Actions are done in the Features folder, which then call the **shared_action** equivalent |

## Application Start

The primary entry point of the app is **app/Application.js**. New services should be instantiated here.

Custom Actions that need to be run on startup should be Sagas listening to the **STORE_INITIALIZED** action. However, if you need something run BEFORE that action, you can do so in **app/redux/Store.js**.

Data is loaded from the local store via redux-persist in **app/redux/Store.js**. _**When creating new reducers, it's important to specify via the transforms which data is to be persisted and which data is to be ignored.**_