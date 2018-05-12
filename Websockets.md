Two way direct communication- client sends a message to the server, server then broadcasts it to all connected clients. Initialised with a handshake. Browser based.
Benefits- uses a single TCP connection (instead of multiple HTTP requsts) which means les latency and better performance.

Node.js has a number of plugins that support websockets such as WebSocket-Node https://github.com/theturtle32/WebSocket-Node

There is also Socket.io framework for Node, built on top of Websockets technology.

