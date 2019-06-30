
* Rendering logic is inherently couple with UI logic:
   * How events are handled
   * How state changes over time
   * How the data is prepared for display
* Separates concerns called components
* Does not require JSX but very helpful to use
* Only should use quotes for string values or curly braces for expressions but not both in the same attribute
* JSX prevents injection attacks
   * By default, React DOM escapes any values embedded in JSX before rendering them
* React elements = descriptions of what you want to see on the screen
* Elements are the smallest building blocks of React apps
   * Element describes what you want to see on the screen
   * Plain objects
   * Cheap to create
* Apps built with just react usually have a single root DOM node
* Elements are immutable
   * Cannot change its children or attributes
   * Represents the UI at a certain point in time
* React only updates what’s necessary
   * React DOM compares the element and its children to previous ones and only applies the DOM updates necessary to bring the DOM to the desired state
