Namespaces

* Namespace = assigning different endpoints or paths
   * Minimizes the number of resources and seperate concers within an appication
   * Default namespace = /
   * The one socket.io clients connect to by default and the one the server istens to by default
   * Identified by io.sockets or io
   * To customize namespaces must use the of function on the server-side
      * ex. const name = io.of('/my-space');
      * On the client side, just need to tel the socket.io client to connect to that namespace   
           *  ex. const socket = io('/my-space');

Rooms

  * Within each namespace you can define channese that sockets can join and leave
  * Join:
     * socket.join('some room');
     * use to or in(do the same thing) when broadcasting or emitting
     * io.to('some room').emit('some event');
     * To leave it is the same syntax as join

Default room

  * Each socket auto joins a room identified by their socket.io id
  * Sending messages from outside
  * When you want to emit events to sockets from outside your socket application

Socket.io-redis
  * Run mutiple socket.io instances in different process or servers that can broadcast and emit events to and from each other

Socket.io-emitter
  * To communicate with socket.io servers easiy from non-socket.io processes