[using express routing](https://expressjs.com/en/guide/routing.html)
* routing - how an app's endpoints (URIs) respond to client requests
* defined by using routing methods of the Express app object that correspond to HTTP methods - e.g. app.get() to handle GET requests, app.post() - basically app.METHOD
* can also use:
  * app.all() to handle all HTTP methods - used to load middleware functions at a path for ALL HTTP request methods - e.g. app.all('/secret', function (req, res, next) { c.l('access secret...') next()})
  * app.use() to specify middleware as the callback function
* routing methods (app.METHOD()) - specify a callback or "handler" function called when the app receives a request to the route (endpoint) and HTTP method - i.e. it "listens" for the requests that match the route and methods and when it finds a match, it calls the specified callback function
* routing methods can have more than one callback function as arguments - this is where we use next() within the body of the function to hand off control to the next callback
* route paths - can be strings, string patterns or regexp
  * n.b. if need to use $ in a path string, enclose it like this: ([/$])
![examples of route paths based on strings](https://github.com/ginapult-401-advanced-javascript/seattle-javascript-401d31/blob/master/assets/css/08%20examples%20of%20route%20paths%20based%20on%20strings.PNG?raw=true)

* route parameters - named URL segments that are used to capture the values specified at their position in the URL - these values are populated in the req.params object; e.g.
  * route path: /users/:userID/books/:bookID
  * request URL: http://localhose:3000/users/34/books/8989
  * req.params: { "userID" : "34", "bookID": "8989" }
* without route params, define routes this way:
  * app.get('/users/:userId/books/:bookId', function (req, res) { res.send(req.params) })
* append a regexp in () to have more control over the exact string that can be matched by a route parameter - e.g.:
  * route path: /user/:userId(\d+) --> one more digits

* route handlers - can be in the form of a function, and array of functions or combos of both
  * **single callback**: app.get('/example/a', function(req,res) { res.send('hello from a!') })
  * **more than one callback**: app.get('/example/b', function (req, res, next) { c.l('the reponse will be sent by next function...') next() }, function (req, res) { res.send('hello from b!) })
  * **array of callback fxns**: 
    * var cb0 = function (req, res, next) { c.l('CB0') next() }
    * var cb1 = function (req, res, next) { c.l('CB1') next() }
    * var cb2 = function (req, res, next) { c.l('Hi from c!') }
    * app.get('/example/c', [cb0, cb1, cb2])
  * ** combo of indep fxns and arrays of functions handling a route**:
    * var cb0 = function (req, res, next) { c.l('cb0') next() }
    * var cb1 = function (req, res, next) { c.l('cb1') next() }
    * app.get('/example/d', [cb0, cb1], function (req, res, next { c.l('the response will be sent by next fxn...') next() }, function (req, res) { res.send('Hi from d!') })

* response methods
  * res.download(), .end(), .json(), .jsonp(), .redirect(), .render(), .send(), .sendFile(), .sendStatus()

* **app.route()** - create chainable route handlers using this - path is a single location, create modular routes reduces redundancy and typos; e.g. of chained route handlers:
  * app.route('/book')
    * .get(function (req, res) { res.send('Get rando book') })
    * .post(function (req, res) { res.send('Add book') })
    * .put(function (req, res) { res.send('Update book') })

* express.Router - creates modular, mountable route handlers
  * router instance is a complete middleware and routing system - referred to as a "mini-app"
  * 1) creates a router as a module, 2) loads a middleware fxn, 3) defines some routes, 4) mounts the router module on a path in the main app:

Router file named birds.js: 
    * var express = require('express')
    * var router = express.Router()

// middleware specific to this router
    * router.use(function timeLog (req, res, next) { c.l('Time: ', Date.now()) next() })

// homepage route defined
    * router.get('/', function (req, res) { res.send('birds home') })

// about route defined
    * router.get('/about', function (req, res { res.send('about birds') })

    * module.exports = router

Then, router module loaded into the app:
    * var birds = require('./birds')

    * app.use('/birds', birds)
With this, the app can handle request to /birds and /birds/about and call the timeLog middleware specific to the route

[express routing](https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4)
Summary:
* Use express.Router() multiple times to define groups of routes
* Apply the express.Router() to a section of our site using app.use()
* Use route middleware to process requests
* Use route middleware to validate parameters using .param()
* Use app.route() as a shortcut to the Router to define multiple requests on a route
-------
* Router - like a mini-express application - doesn't bring in views or settings but gives us routing APIs like .use, .get, .param and route
  * powerful because we can create multiple express.Router()s and then apply them in our app. We can have ones for our basic routes, authenticated ones, and API ones. Makes our app more modular and flexible

* example given:
* features:
  * basic routes: /home /about
  * route middleware: log reqs to console
  * route with params
  * rout middleware for params
  * login routes - doing GET and POST on /login
  * validates a param passed to a certain route

* app structure - 2 files:
  1. package.json - to set up node packages
  2. server.js - to set up app and build routes (later we move these to own files to keep them modular)

1. start node app using package.json - only need Express, so npm install, **notice that server.js is defined as "main" in the package.json - so that's the file that node will use**
2. server.js:
  **Base setup**
  * var express = require('express');
  * var app = express();
  * var port = process.env.PORT || 8080;

  **Routes setup**
  * >> before: 
    *app.get('/sample', function (req, res) { res.send('sample!'); });

  * >> now with Router:

  1. **call instance of express.Router()**
    * var router = express.Router(); --> get instance of router

  2. **apply routes to it**
    * router.get('/', function(res,req) { res.send('home'); });
    * router.get('/about', function(res,req) { res.send('about'); });

  3. **tell app to use the routes**
    * app.use('/', router);

  **Start server setup**
  * app.listen(port);
  * c.l('Magic happens on port ' + port);
-----
* route middleware in express (router.use())  - a way to do something before a request is processed - e.g. check for user auth, log data for analytics, anything we want to do before responding to sender; e.g. (in server.js):
  1. get a router instance: var router = express.Router();
  2. create route mw that will happen on every request:
    * router.use(function(req, res, next) { c.l(req.method, req.url); next(); }); 
  2a. homepage route (lh:3000):
    * router.get('/', function(req, res) { res.send('home!'); });
  2b. about page route (lh:3000/about):
    * router.get('/about', function (req, res) { res.send('about!');
  3. apply routes to app: app.use('/', router);

* n.b. order is very important! won't run if placed after the route

* **route with params**
  1. get instance of router: var router = express.Router();
  2. route with params (lh:8080/hello/:name):
    * router.get('/hello/**:name**', function (req, res) { res.send('hello ' + **req.params.name** + '!'); });
  3. apply routes to app: app.use('/', router); 
  4. got to lh:8080/hello/**holly** - should see "Hello, Holly!"

* name validation - use a special mw for this - .param() mw
  1. get instance of router: var router = express.Router();
  2a. route middleware to validate :name 
    * router.param('name', function (req, res, next, name) { <code here> c.l('doing name validations on ' + name); --> once validated, then it will save the new item:
    * req.name = name; next(); });
  2b. route with params (lh:8080/hello/:name):
    * router.get('/hello/:name', function (req, res) { res.send('hello ' + req.name + '!'); });
  3. apply routes to app: app.use('/', router);

* route mw for params can be used to validate data coming in, such as a token for a RESTful API to make sure user can access

* **app.route** - simple and clean - similar to app.get, but a shortcut to call the Express Router. Intead of calling express.Router(), we call app.route and apply routes there
  * allows us to define multiple actions on a single login route - we use GET to show the login form and POST to process it

    * app.route('/login')
      * .get(function(req, res) { res.send('loginform'); })
      * .post(function(req, res) { c.l('processing'); res.send('processing the login form!'); });
