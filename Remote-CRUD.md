* Summary of what the code snippets are doing from : https://redux.js.org/advanced/example-reddit-api

* Entry point:
    * Renders the root element
* Action creators and constants
    * Creates functions and are defining their types and payload
    * Also creating functions that are dispatching and fetching info
* Reducers
    * Sets state
    * Creates switch statements where each case is based on an action that was defined in the action file
* Store
    * Creating the store and importing middleware like thunk
* Container Components
    * The App component is connected to the store
    * Creates functions and sets up dispatching
* Presentational Components
    * Not connected to store and does not need local state. Purely to render elements on DOM 