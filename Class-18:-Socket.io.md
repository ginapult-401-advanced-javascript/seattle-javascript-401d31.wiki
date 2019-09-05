Socket.IO from Class Notes
![socket.io illustration](https://github.com/ginapult-401-advanced-javascript/seattle-javascript-401d31/blob/master/assets/css/socketio-illust.png)
* real-time communication between server and clients - more flexible way to interact with clients and users
* not used all the time because way more expensive

--

[Web Sockets](https://en.wikipedia.org/wiki/WebSocket)
* web sockets computer communications protocol
* distinct from HTTP, compatible with it
* websocket handshake - uses HTTP header to change from HTTP to websocket protocol
* enables interaction between a web browser and web server - real-time data transfer from and to the server
* provides a standard way for server to send content to the client without being first requested by client - keeps connection open - two-way conversation between client and server
* communication over TCP port 80 or 443

[Socket.io Tutorial](https://www.tutorialspoint.com/socket.io/)
* enables real-time bidirectional event-based communication
* works on every platform, browser or device
* focuses on reliability and speed
* built on WebSockets API (Client-side) and Node.js - NPM
*** used to build moderately complex real-time websites, back-ends for mobile apps and push notification systems**
* socket.io JS library for real-time web applications
* two parts: a client-side library that runs in the browser, server-side library for node.js - both have identical API
  * examples of real-time applications
    * instant messengers
    * push notifications
    * collaboration applications
    * online gaming
* server can push messages to clients when an event occurs, the server will get it and push it to the concerned connected client
* powerful JS framework on GitHub
* use express because makes it easy to define routes and other things
