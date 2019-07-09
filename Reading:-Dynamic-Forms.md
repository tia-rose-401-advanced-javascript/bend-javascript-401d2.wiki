* Forms work differently in React
* Form data is usually handled by the component rather than the DOM and is implemented using controlled components

![Form Diagram](https://process.filestackapi.com/cache=expiry:max/Qb7pi8kTzenybAUcijaB)

* The container component is in charge of maintaing the state while the input, select and the checkbox components are "dumb".
    * Call back functions are used to handle form events
* Uncontrolled components = input and text area
* React recommends using controlled components
* Dumb components aka presentational components are concerned with how things look and contain in the actual DOM markup
     * Input - displays a one-line filed
     * Select - displays a list of drop-down items
     * CheckBox - option (an array of available options) selectedOptions (an array of selected values)
     * Text area
     * Button  
* Form actions
     * handleClearForm - will clear the state and  set it back to its initial values
     * handleFormSubmit - takes care of making AJAX requests to the server