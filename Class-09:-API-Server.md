[express router.param() middleware](https://expressjs.com/en/4x/api.html#router.param)
* router.param(name, callback) - adds callback triggers to route params - name is the param and callback the function
* params of the callback are:
  * req - request object
  * res - response object
  * next - the next middleware function
  * the value of the name param
  * the name of the param
n.b. unlike app.param(), router.param() doesn't accept an array of route params - e.g. when :user is present you can map user loading logic to automatically provide req.user to the route:
  * router.param('user', function (req, res, next, id) {
    * User.find(id, function (err, user) { if (err) { next(err) } else if (user) { req.user = user next() } else { next(new Error('failed to load user')) } }) })

* param callback functions are local to the router where they're defined - not inherited - therefore only triggered by route params defined on router routes
* param callback called only once in a req-res cycle, even if the param matches multiple routes

[mongoose middleware](https://mongoosejs.com/docs/middleware.html)
* 4 types: document, model, aggregate, query

1. **document** - "this" refers to the document - it is supported for the following functions
  * validate
  * save
  * remove
  * init (n.b. init hooks are synchronous)

2. **query** - "this" refers to the query - supported for:
  * count, deleteMany, deleteOne, find, findOne, findOneAndDelete, findOneAndRemove, findOneAndUpdate, remove, update, updateOne, updateMany

3. **aggregate** - for MyModel.aggregate() - executes when you call exec() on an aggregate object - "this" refers to the agg object

4. **model** - "this" refers to the model, it's supported for the insertMany model function

* all middleware types support pre and post hooks

* schema.pre middleware - executed one after the other when each mw calls next();
  * in mongoose, instead of calling next(), you can use a function that returns a promise - async/await; e.g.:
    * schema.pre('save', function() { return doStuff().then(() => doMoreStuff()); }); -- or in node.js:
    * schema.pre('save', async function() { await doStuff(); await doMoreStuff(): });

n.b. using next() call does not stop the rest of the code from executing - you use the early return pattern to prevent the rest of your middleware from running when you call next():
  * var schema = new Schema(..);
  * schema.pre('save', function(next) { if (foo()) { c.l('calling next!'); **return** next(); } c.l('after next'); });
^^ n.b. this above will make sure the rest of the function doesn't run on next if you have the return there; if you remove it, it will continue on to the next function

* use cases - useful for atomizing model logic as well as:
  * complex validation
  * removing dependent docs (i.e. when you remove a user, all their blog posts go too)
  * asynchronous defaults
  * asynchronous tasks that a certain action triggers

* errors in pre hooks - if any pre hook errors out, mongoose will stop executing subseq mw and instead pass an error to the callback or reject the returned promise

* schema.post middleware - executed after the hooked method and all of it's pre mw have completed - e.g. schema.post('init', function(doc) { c.l('initialized', doc._id); --> init could eb validate, save, or remove too

* **async post hooks** - if post hook function takes at least 2 params, mongoose assumes that the 2nd is a next() function: 

e.g.#1 - takes two params and is an async post hook: schema.post('save', function (doc, **next**) { setTimeout(function() { c.l('post1'); next(); }, 10); }):

e.g.#2 - will not execute until the 1st mw calls next(): schema.post('save', function(doc, next) { c.l('post2'); next(): });

* save/validate hooks - save() triggers validate() because mongoose built-in pre('save') hook that calls validate().So all pre('validate') and post('validate') hooks get called before any pre('save') hooks

* naming conflicts - query and document hooks for remove(): schema.pre('remove', function() { console.log('Removing!'); }); doc.remove(); --> prints removing! Model.remove(); --> does nto print removing!, query mw for remove is not executed by default

* query mw and doc mw differ in that in doc mw, "this" refers to the doc being updated; in query mw, mongoose doesn't have a reference to the doc so "this" refers to the query object rather than the doc object being updated

* error handling mw - special kind of post mw that executes specifically when an error occurs - useful for reporting errors and making error messages more readable
  * error handling mw takes one extra parameter - the error that occurred as the first param to the function
  * error handling mw also works with query mw

* aggregation hooks - Model.aggregate(); the Aggregate#pipeline() function useful for adding stages to the beginning of the pipeline from middleware

* synchronous hooks - do not support functions that return promises or receive a next() callback - only init hooks are synchronous because the init() function is - must throw a synchronous erro for an init hook - init mw does NOT handle promise rejections