[Node Event Emitters Explained](https://medium.com/technoetics/node-js-event-emitter-explained-d4f7fd141a1a)
* Node.js core API based on asynch event-driven architecture
* emitters - periodically emit events that cause listener objects to be called
* all objects that emit events are members of EventEmitter class
* eventEmitter.on() function allows one or more functions to be attached to named events emitted by the object
* when EventEmitter object emits an event, all of the functions attached are called synchronously
* all values returned by called listeners are ignored and discarded
* all listeners attached to event object are called by the EventListener object synchronously in the order they are registered or attached to the event object
* to break the flow and switch from sync to async, we use setImmediate() or process.nextTick() methods
* listener invoked only once using eventEmitter.once(), every time using eventEmitter.on() method

[Event Driven Programming](https://alligator.io/nodejs/event-driven-programming/)
* event-driven programming - logical pattern we can choose to confie programming within to avoid issues of complexity and collision
* web-browser - event e.g. click events or keydown events - have associated functions when triggered that make a change to the user interface in some way
* Event Handler - callback function called when an event is triggered
* Main Loop - listens for event triggers and calls the associated event handler for that event
* EventEmitter - Node.js provides useful module that allws us to get started with Event Driven Programming
  * access the EventEmitter class through the events module
  * once imported (const EventEmitter = require('events').EventEmitter;), create a new object form the class to start using it (const myEventEmitter = new EventEmitter;)
* e.g. chat room function that alerts everyone when a new user has joined the chat room
  * need an event listener for a userJoined event - write a function that does this
  * then use EventEmitters.on() method to set the listener
  * next step: make sure that our chat room triggers a userJoined event - EventEmitter has an .emit() method that is used to trigger the event
  * we trigger the event from within the login function
* removing listeners - use removeListener or removeAllListeners methods - n.b. you have to pass a reference to the exact function you want to remove for the former (so don't use anonymous event handling functions) - chatRoomEvents.removeListener('message', displayMessage);
* Object Oriented Programming and Event Driven Programming
  * OOP - promotes the idea that all behavior of an individual unit or object be handled from code within that unit - apps built with many different units taht all speak to and interact with eachother
  * EDP - by registering event listeners we can reverse the flow of communication between our objects - rather than an object needing to reach inside another object to trigger a function, our objects can just emit events and whichever objects are listening to those events will process it the way they've been told to do so
