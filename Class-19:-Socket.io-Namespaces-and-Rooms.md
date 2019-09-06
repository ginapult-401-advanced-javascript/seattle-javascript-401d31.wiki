[Rooms and Namespaces](https://socket.io/docs/rooms-and-namespaces/)
![socket.io namespaces and rooms](https://divillysausages.com/files/socketio_intro/socket-io-nsp-room.png)
* socket.io allws you to namespace your sockets - assign different endpoints or paths
* minimizes the number of resources (TCP connections)  and separates concerns within app to separate communication channels
* default namespace - '/' - server listens to this one by default - indentified by io.sockets or just io; e.g. io.sockets.emit('hi', 'everyone'); or io.emit('hi', 'everyone');
* each namespace emits a connection event - receives each scoket instances as a param: e.g. io.on('connection', function(socketInstance){ socket.on('disconnect', function (){ });
* custom namespaces - call the "of" function:e.g. const nsp = io.of('/namespace-1'); nsp.on('connection', function(socketInstance) { console.log('someone connected');}): nsp.emit('hi', 'everyone');
  * on client-side - tell socket.io client to connect to the namespace - const socket = io('/my-namesapce');
* Rooms - within each namespace, you can define arbitrary channels that sockets can join and leave
  * joining - e.g. io.on('connection', function(socketinstance) { socket.join('some room'); });
    * then use "to" or "in" (same thing) to broadcast/emit: e.g. io.to('some room').emit('some event');
  * leaving - same as joining but just with "leave" instead of "join"
  * default room - each socket has a random, unguessable, unique id - Socket#id - each socket automatically joins a room id'd by this id - makes it easy to broadcast messages to other sockets
* disconnection - when disconnecting, sockets leave all channels they were part of automatically

[Remote Connections](https://socket.io/docs/rooms-and-namespaces/#Sending-messages-from-the-outside-world)
* if you want to emit events to sockets in namespaces/rooms from outside the context of socket.io processes, you can implement your own channel to send messages into the process using two modules:
  * socket.io-redis - this adapter implements the new channel
  * socket.io-emitter - to then emit messages from any other process to any channel

