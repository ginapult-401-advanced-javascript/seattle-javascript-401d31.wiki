[http basics](https://code.tutsplus.com/tutorials/http-the-protocol-every-web-developer-must-know-part-1--net-31177)
* Three pillars of http communication: URL structure, verbs and status codes
* understanding http is crucial for having a clean, simple and RESTful interface between two end points
* request and response headers
* communication between hosts and clients via request/response pair
* stateless protocol - does not keep state between exchanges
* takes place over TCP/IP usually - default port: 80
* URLs - uniform resource locators - http(_PROTOCOL_).//www.domain.com(_HOST_):1234(_PORT_)/path/to/resource(_RESOURCE PATH_)?=b&x=y(_QUERY_)
* Verbs - action to perform via http verbs
** GET - fetch/read
** POST - create
** PUT - update
** DELETE - delete
** Others: HEAD (like GET without body), TRACE (diagnostics), OPTIONS (server capabilities)
* Status Codes - server responds with these
** 1xx: **INFORMATIONAL**
** 2xx: **SUCCESS**
*** 202: accepted
*** 204: no content
*** 205: reset content
*** 206: partial content
** 3xx: **REDIRECTION**
*** 301: moved permanently
*** 303: see other
*** 304: not modified
** 4xx: **CLIENT ERROR**
*** 400: bad request
*** 401: unauthorized
*** 403: forbidden
*** 405: method not allowed
*** 409: conflict
** 5xx: **SERVER ERROR**
*** 501: not implemented
*** 503: service unavailable

![Request and Response Message Formats](https://cdn.tutsplus.com/net/authors/jeremymcpeak/http1-req-res-details.png)

n.b. it's mandatory to place a new line between the message headers and the body
* headers
** general: both request and response
** request-specific
** response-specific
** entity headers - provide meta info about the content

* to view http traffic: chrome/webkit inspector - network > headers

* expressJS for reading (request)
** req.body - get the request body
** req.query - get the query fragment of the URL
* expressJS for writing (response)
** res.status
** res.set
** res.send - send html, json
** res.sendFile - transfer a file to client
** res.render - render an express view template
** res.redirect - redirect to a different route (code 302)

* jQuery Ajax
** allows you to read response messages and modify request messages

[why swagger api documentation](https://swagger.io/solutions/api-documentation/)
* takes manual work out of API documentation - can generate, visualize and maintain API docs
* can automatically generate documentation from API definition

[Video: what is a REST API?](https://www.youtube.com/watch?v=Q-BpqyOT3a8)
* API: application program interface - here we talk about web APIs - structured request and structured response
* analogy 1: me -- waiter (API) -- kitchen 
* analogy 2: request -- box formatted to take certain shapes (API standard) -- response (output)
* REST - REpresentational State Transfer - lets us use http requests to format the messages
** treats server objects as resources that can be created, updated or destroyed or deleted (e.g. blog post in db) - POST, DELETE, etc. - uses http and json and can be used by virtually any programming language
** RESTful API - conforming to the constraints
* http methods
** GET: retrieve
** POST: (e.g. web form most cases)
** PUT: updates - send a request to endpoint URI with id to specific resource - so server knows which to update
** DELETE: delete specified resource on the server (needs ID)
![REST Endpoint Examples](https://github.com/ginapult-401-advanced-javascript/seattle-javascript-401d31/blob/master/assets/css/endpoints%20for%20REST%20requests.PNG?raw=true)
* authentication
* github api has great documentation