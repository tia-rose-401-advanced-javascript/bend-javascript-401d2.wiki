Concepts you should know

* The Component Life-cycle
   * Details the life of a component
	![Diagram](https://cdn-images-1.medium.com/max/800/1*U13Mlxz_ktcajaeJCyYkwg.png)
	* A component can only be in one stage at a time
		* Starts with mounting and moves onto updating
		* Stays in updating until it gets removed from the virtual DOM
		* Then it goes into the unmounting phase and gets removed from the DOM
	* Allows us to run code at specific points in the component's life or in response to changes in the component's life

* Mounting
   * The constructor is where you would initialize the component state
   * Render - returns the JSX
   * ComponentDidMount - where you can do asynchronous calls to the database or directly manipulate the DOM

* Updating
   * Triggered every time state or props change
 	* constructor not called
   * shouldComponentUpdate runs
	* Compares old props/state with the new set of props/state
		* Can determine if the component should re-render or not by returning true or false
			* If false, the update cycle ends
		* If true, React re-renders and getSnapshotBefore Update runs afterwards

* Unmounting
   * Last stage of the component life-cycle
	* componentWillUnmount runs right before the component is removed
		* Will need to clean up any open connections such as WebSockets or intervals

* Other Lifecycle Methods
    * forceUpdate
	* directly causes a re-render
	* should be avoided
    * getDerivedStateFromError
	* Not directly part of the component life-cycle
	* getDerivedStateFromError runs so you can update state to show an error has occurred
		* used widely

* High-Order Components
    * HOC - high order component
       * a function that takes a component and returns a new component
	Ex. connect - get a HOC back and can use it to wrap a component 
    * Allows use to abstract shared logic between components into a single larger component
    * Good case is authorization (not needed in every single component)

* React State and setState()
    * Only way to change state is to use setState()
 	* Takes an object and merges it into the current state 
    * Asynchronous - won't update exactly after you call setState() 
    * Passing setState() a function provides two benefits: 1. Allows us to take a static copy of our state that will never change on its own. 2. It will queue setState calls() so they run in order
     * prevState() holds the vaule of state before setState() is triggered
	* ex.this.setState((prevState, props) => {
        return ({ counter: prevState.counter + 1})

* React Context
   * Global state for components; allows us to create global context objects that can be given to any component made
   *  Allows us to share data without having to pass props down all the way through the DOM