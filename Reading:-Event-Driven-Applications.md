Node.js event emitter explained

* Certain type of objects called emitters periodically emit events that cause listener objects  to be called.

* All objects that emit events are members of EventEmitter class. These objects expose an eventEmitter.on() function that allows one or more functions to be attached to named events emitted by the object.

* By default, all listerners attached to a particular event object are called the EventListener object synchronously in the order in which they are registered or attached to the event object.

* To switch to an asynchronous mode, you use the setImmediate() or process.nextTick() methods.



Event-Driven Programming in Node.js

* Event-Driven Programming concepts:
  1. An Event Handler is a callback function that will be called when an event is triggered
  2. A Main Loop listens for event triggers and calls the assocaited event hander for that event

* Access the EventEmitter class through the events module. Once imported, then create a new object from tht class to start using it

* To remove event listeners in EventEmitter, can use the removeListener or removeAllListerners method
   * Comes built-in with Node, and must pass a reference to the exact function you wish to remove when using the removeListener method
   * Best to name your event handling functions and declaring them before you register the event listener versus leaving them anonymous.

* The Object Oriented approach promotes the idea that all behaviour of an unit/object be handled from code within that unit.

* Event-driven programming usually reverses the flow of communication between our objects
* Rather than an object needing to reach into another object to trigger a function, objects can just emit events and whichever objects are listening to those event will process it in the way they have been told to.