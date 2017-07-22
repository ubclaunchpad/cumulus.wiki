# High Level Protocol

1.) Set up a Cumulus peer. If no connection addresses are provided we just wait for incoming connections, otherwise we connect to the target peer.

2.) As soon as we have a connection with another peer we request information about the peers it is connected to so we can connect to them or their peers (recursive strategy). There is an upper bound on the number of peers we are connected to simultaneously and `MaintainConnections` will keep us as close to the MaxPeers limit as possible.

3.) Send and receive messages with peers over the network. When a peer leaves we notice the connection has been closed and try to connect to another peer to make up for the loss.

## Peer

A Peer is basically just a wrapper around a TCP connection, so each Peer acts as an interface to another Cumulus node on the network. 

We start a local peer by simply listening on a given TCP port. When we receive a connection from another peer we open a new TCP connection to communicate with that peer over (see the `conn` package for details). Once the connection has been established each node will request peer info from the other, and will respond to the peer info request with the TCP/IP address it's listening on. This exchange happens in `exchangeListenAddrs()`.

### ConnectionHandler

Each new connection will be handled using the `ConnectionHandler`. The `ConnectionHandler` will create a `Peer` object and add it to the `PeerStore` where we keep all the `Peer` objects representing our connections with remote Cumulus nodes. Then we start the dispatcher.

### Dispatcher

`Dispatch()` is started as a goroutine by `ConnectionHandler` after the `Peer` is created. It listens on the peer's connection for incoming messages and handles them depending on their type (`Push`/`Request`/`Response`).

### Messages

The concrete type `Message` wraps a payload and its type. The type must always be one of `Request`, `Response`, and `Push`. The `MessagePayload` interface is used to represent these three concrete payload types when returning a payload from the `Read` function in the `msg` package.

#### Push Messages

`Push` messages contain resources (either `Transaction`s or `Block`s), and do not require responses. Any `Push` messages received by the dispatcher are handled by the `PushHandler` that is set on the peer receiving the message with either `peer.SetDefaultPushhandler()` or `p.SetPushhandler()`. If no `PushHandler` is registered for the peer receiving the `Push` message it gets dropped. `Push` messages can be sent to individual peers when new transactions arrive or blocks are added to the blockchain using `p.Push()`, or they can be broadcast to every peer we are connected to using `Broadcast()`.

#### Request and Response Messages

`Request` messages are the mechanism by which Cumulus nodes request `Block`s and addresses of peers we can connect to, and require responses. Any `Request` messages received by the dispatcher are handled by the `RequestHandler` that is set on the peer receiving the message with either `peer.SetDefaultRequesthandler()` or `p.SetRequesthandler()`. If no `RequestHandler` is registered for the peer receiving the `Request` message it gets dropped. The `RequestHandler` will return a `Response` with an ID that matches that of the received request, and will contain either a `ProtocolError` or the requested resource.

To send a request we call `p.Request()` with a request message and a response handler. When a response with an ID matching that of the request arrives at the dispatcher for a peer it is passed to the response handler passed to `p.Request()`.

