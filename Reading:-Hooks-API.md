* What is a hook?
  * Functions that let you "hook into" React state and lifecycle features from function components
  * Do not work inside classes

* Effect Hook
  * useEffect - adds the ability to perform side effects from a function component
	* Telling React that your component needs to do something after render
	* Same purpose as componentDidMount, componentDidUpdate, componentWillUnmount in React classes
	* Effects are declared inside the component so they have access to its props and state
		*By default, React runs the effects after every render including the first render

* useState returns the current state value and a function that lets you update it
   * similar to this.setState but does not merge the old and the new state together
* Can use State Hook more than once in a single component
* Hooks let your organize side effects in a component by pieces that are related
* Hooks are JavaScript functions with two additional rules:
   * Hooks can only be called at the top level
	* Not inside loops, conditions or nested functions
   * Only call hooks from React function components
* Hooks are a way to reuse stateful logic, not state itself
* Each call to a Hook has a completely isolated state
 