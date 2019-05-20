Eloquent  JavaScript - Chapter 20
***

* Node.js allows you to apply JS outside of the browser
* Part of the node environment = array, math, json
*  Not part of the node environment - browser functionality
       * Need the module system
* Common built-in modules - fs module
* File system module
* Exports functions for working with files and directories

ES6
***

* Generators
    * Subtype of iterators
    * Use function* and yield together
    * Example:
       function*range(start, end, step){
       while (start < end){
       yield start;
       start += step
       }   
     }

Test Driven Development
***

* Reasons:
    * Forces one to think
    * Makes you be specific about what you are trying to do
    * Makes debugging easier
    * Makes coding more fun
    * Behavior Driven Development (BDD)
      *  DESCRIBE a thing. IT should do something
      * EXPECT() = does the checking
