Shallow Rendering APO
* Useful to constrain yourself to testing a component as a unit
* Also ensures that your tests are not indirectly asserting on behaviour of children components


Static Rendering API
* Uses enzyme's render function to generate HTML from your React tree and analyze the resulting HTML structure

Full Rendering API
* Ideal for use cases where you have components that may interact with DOM APIs
* Also ideal when you need to test components that are wrapped in higher order components
* Full DOM rendering requires that a full DOM API be available at the global scope	
     * Must run in an environment that 'looks like' a browser 
         * If you run tests outside of a browser then it is recommended to use jsdom (a headless browser implemented in full JS)
  

Snapshot Testing
* Very useful tool when you want to make sure your UI does not change unexpectedly
* Normal snapshot test for a mobile app renders a UI component and compares it to a reference snapshot file stored alongside the test
   * Will fail if the two snapshots do not match 