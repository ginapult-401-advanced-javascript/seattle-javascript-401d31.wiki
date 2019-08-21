[using express middleware](https://expressjs.com/en/guide/using-middleware.html)
* Express - routing and middleware web framework - essentially a series of middleware function calls
* Middleware - functions that have access to the request object (req), the response object (res), and the next middleware function in the app's request-response cycle
* Middleware functions
  * execute any code
  * make changes to the req and res objects
  * end the req-res cycle
  * call the next middleware function in the stack
**n.b. If the current middleware function does not end the req-res cycle, it must call next() to pass control to the next middleware function, otherwise the req will be left hanging.**
* Types of middeware in an Express app:
  * Application-level - app.use and app.METHOD functions - var app = express()
  * Router-level - like app-level, but bound to an instance of express.Router() - var router = express.Router()
  * Error-handling - always takes 4 arguments (err, req, res, next)
  * Built-in - express.static, express.json, express.urlencoded
  * 3rd party - adds functionality to Express apps e.g. var cookieParser = require ('cookie-parser'), and app.use(cookieParser())

[express middleware](https://codefellows.github.io/code-401-javascript-guide/reference/submission-instructions/labs/)
* middleware functions have access to req and res objects, and the next middleware function in the app's req-res cycle
  * e.g. app.use(function(req, res, next) {
    console.log("A new request received at " + Date.now()):
    next(); <-- very important - tells that more processing is required for the current req and is in the next middleware function/route handler
  });
* to restrict to a specific route, provide the route as the first argument of app.use - e.g. app.use('/things', function (req, res, next){ - only then will it log the time instead of every time
* order of middleware calls
![order of middleware](https://github.com/ginapult-401-advanced-javascript/seattle-javascript-401d31/blob/master/assets/css/order%20of%20middleware.PNG)
* they are between both req and route handler (where response is sent) and route handler and response)
![middleware flow summary](https://www.tutorialspoint.com/expressjs/images/middleware_desc.jpg)
* popular 3rd party middleware:
  * body-parser - parses the body of requests with payloads attached to them
  * cookie-parser - parses cookie header and populates req.cookies with an object keyed by cookie names
  * express-session - creates a session middleware with given options
