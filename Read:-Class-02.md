* Delegate prototype = an object that serves as a base for another object
     * The object gets a reference to the prototype
     * When you try to access a property on the new object, it checks its own property first; if it doesn't         find it there, then it checks the prototype.
     * Method delegation can preserve memory resources because you only need one copy of each method to be shared by all instances
          * Not good for storing state
* Concatenative Inheritance/ Cloning/ Mixins
     * Concatenative Inheritance - the process of copying the properties from one object to another without retaining a reference between the two objects
     * Cloning - great way to store default state for objects
     * Use Object.assign();
* Mixins - turn any object into an event emitter