[fs module docs](https://nodejs.org/dist/latest-v6.x/docs/api/fs.html)
* this is node.js v6.17.1 documentation for File System - using require('fs') - methods have async (always takes callback as last arguement) and sync forms (exceptions immediately thrown - use try/catch to handle exceptions.

[understanding error first callbacks](http://fredkschott.com/post/2014/03/understanding-error-first-callbacks-in-node-js/)
* errorback, errback, node-style callback - standard for node.js callbacks
* defining: 1) first argument of callback is reserved for an error; 2) second argument of callback is for successful data response
* fs.readFile() - takes in a file path to read from, and calls your callback once it's finished
* handling errors - propagating

[eloquent javascript - asynch - c11](https://eloquentjavascript.net/Eloquent_JavaScript.pdf)
* a way to not let the processor sit idle when it could be doing some other work in the meantime
* operating system switches the processor between multiple running programs, but for a single program to make progress while waiting for a network request, we use Async Programming
* async allows multiple things to happen at the same time
* implemented using callbacks, functions called when actions complete; event loops schedule callbacks so that execution doesn't overlap; helped by: promises (objects that represent actions that might complete in the future) and async functions (allow you to write async program as if it were sync)
* use threads for sync - waiting for actions to finish implicit in sync; explicit - under our control - in async
* a promise is an async action that may complete at some point and produce a value - can notify when its value is available
* event loops - JS environment will run only one program at a time - a big loop around the program called the event loop - when nothing to do, it stops, and new events added to the queue and executed one after the other

[ydkjs - async](https://github.com/getify/You-Dont-Know-JS/blob/master/async%20%26%20performance/ch1.md)

[ydkjs - callbacks](https://github.com/getify/You-Dont-Know-JS/blob/master/async%20%26%20performance/ch2.md)


