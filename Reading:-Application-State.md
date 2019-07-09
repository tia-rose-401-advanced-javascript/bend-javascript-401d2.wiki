Redux
* What is Redux?
   * A predictable state container of JS apps
* Why use Redux?
    * Large apps with a lot of moving pieces where state management becomes a huge concern
	* No performance concerns or difficult test-ability
    * Things you get using Redux: logging, hot reloading, time travel, universal apps, record and replay
    * Over 60% of React apps use Redux - shows employers you can maintain previous code bases built in Redux

* Bank example:
    * Action: Withdraw Money
    * Redux Store: The bank vault
	* Keeps your state intact
    * Reducer: Teller
	* Single point of truth for state / keeps state safe
     * If you want to update the state you need to tell Redux with an action
     * State is read-only - can only change it with an action
     * Action is an object and ALWAYS has  a type  that describes the action
     * Must convey your action to the reducer
     	* Usually by dispatching an action
	* Reducer knows that to do

Testing:

* Dependencies: 
     * babel-jest = used to support ES6 an d ES7 for tests
     * enzyme = developed by Airbnb to make it easier to assert React Components
     * react-test-rendered = Used to grab snapshot of DOM tree rendered by React DOM/React Native components
     * redux-mock-store = Used to mock the Redux store

* Reducers:
    * Important to test the initial state an then every switch/case in the reducer to see if the action and/or payload will produce expected results.
