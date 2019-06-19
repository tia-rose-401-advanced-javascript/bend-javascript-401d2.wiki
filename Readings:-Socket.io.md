WebSocket vs Socket.io

WebSocket:
* A communication protocol between client and server over a TCP connection
* Remains open all the time to allow real-time transfer
* When a client triggers a request to the server,it does not close the connection on receiving the response, but persists and waits for the client or server to terminate the request

* Features
   * Helps in real=time communication between client and server 
   * Helps in transforming to cross-platform in a real-time world between client and server
   * Provides full duplex communication – HUGE

* Need
   * Full duplex communication helps in persisting connection
   * Provides the accuracy and efficiency
   * Removed overhead and complexity
   * Real-time communication is effortless and efficient

Socket.IO
* A library that enables real-time and full duplex communication between client and server
* Uses the WebSocket protocol

* Divided into two parts:
   * Client side: the library that runs inside the browser
   * Server side: library for Node.js

* Key features:
   * Helps in broadcasting to multiple sockets at a time and handles connections transparently
   * Works on all platform, server or device
   * Auto upgrades to the requirement of WebSocket
   * Requires both libraries to be used on the client as well as the server

Event Handling
   * Work based on events
      * Connect – whether or not the socket is connected; a Boolean value
      * Message – When the server sends a message using the send function
      * Disconnect - whether or not the socket is disconnected; a Boolean value
      * Reconnect – When the client is in the process of connecting
      * Ping – when a pink packet is written out to the server
      * Join and
      * Leave
      * Connect_error
      * Connect_timeout

