Two way direct communication- client sends a message to the server, server then broadcasts it to all connected clients. Initialised with a handshake. Browser based.
Benefits- uses a single TCP connection (instead of multiple HTTP requsts) which means less latency and better performance.
Websockets uses publish-subscribe (Pub/Sub) pattern. Pub/Sub is a one-way messaging, event-driven manner of writing code. With Pub/Sub a number of subscribers subscribe to receive messages from a specific topic. Publisher then does not need to know who the subscribers are when publishing messages on that topic.

Node.js has a number of plugins that support websockets such as WebSocket-Node https://github.com/theturtle32/WebSocket-Node

Socket.io
There is also Socket.io framework for Node, built on top of Websockets technology.
Socket.io allows to use the same API on client and server side. Both client and server emit events and listen for events.

A connection in Socket.io is initiated with a handshake that can be simply client sending their url to server.

