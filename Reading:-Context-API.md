
* Context allows us to pass data without having to pass props down at every single level

* Why Use Context:
	* Designed to share data that can be considered global
	* We can avoid passing props through intermediate elements

* Before Using Context
	* Context is primarily used when some data needs to be accessible by many components at different levels
	* Apply it sparingly since it makes is difficult to reuse components

* React.createContext
	* Creates a context object
	* When React renders a component that subscribes to the context object and will read the current context value from the closest matching Provider in the tree
	* defaultValue = only used with an component does not have a matching provider above it in the tree

* Context.Provider
	* Every Context object has a Provider React component that allows consuming components to subscribe to context changes
	* The value props is passed to consuming components that are descendants of the Provider
		* One Provider can be connected to many consumers
		* Providers can be nested to override values deeper within the tree
	* All consumers that are descendants of a Provider will re-render whenever the Provider’s value prop changes

* Class.contextType
	* On a class can be assigned a Context object created by React.createContext( )
	* Allows us to consumer the nearest current value of that context type using this.context

* Context.Consumer
	* Subscribes to context changes
	* Allows us to subscribe to a context within a function component
	* Requires a function as a child
	* receives the current context value and returns a React node
