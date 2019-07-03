Understanding React 'setState'

* State - can be anything
  * Ex. If a user is signed in or not; blog posts; if something is or isn't open
* setState - only legitimate way to update state after initial state setup
* Reconciliation - How React updates the DOM
  * React creates a new tree containing the relative elements in the component
  * Does not change the entire tree unless the root of the tree is changed
* Never mutate state directly; Always use setState()
  * Will cause components to not re-render
* When calculating state based on the component's previous state, you can not trust this.state to hold the correct state immediately after calling setState()
  * Need to use an updater; Allows you to access the current state and put it to use immediately to update other items

Function vs Class-Components in React
* Lifecycle Hooks
  * Easier to setState()
  * Need to utilize class components
*Why functional?
  * Easier to read and test
  * Use less code
  * Easier to modularize
  * Performance boost
  * Best used for presentation components which doesn't have its own state or need a lifecyle hook

Handling Events
* React events are named using camelCase
* JSX passes a function as the event rather than a string
* Must use e.preventDefault()
* Do not need to call addEventListener to add listeners to a DOM element after it is created

Forms
* Forms keep some internal state
   * Specifically: input, textarea and select 

