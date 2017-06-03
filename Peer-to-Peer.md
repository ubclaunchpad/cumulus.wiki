# Basic Host
A [Basic Host](https://godoc.org/github.com/libp2p/go-libp2p/p2p/host/basic) has a [Multiaddress](https://godoc.org/github.com/multiformats/go-multiaddr) and communicates with peers over the network through an interface called a Swarm. 

## Host Multiaddresses
The host multiaddress takes the form
```
/ip4/<public IP address>/tcp/<TCP port>/ipfs/<unique host ID>
```
and might look something like this:
```
/ip4/127.0.0.1/tcp/8000/ipfs/QmX6P3zJ9DhmW8nqMiC4gj7mMMi7YS7gGt9AWEMh6SrYWT
```
Hosts use these multiaddresses to identify each other over the network and store their own and their peers' addresses in a [Peerstore](https://godoc.org/github.com/libp2p/go-libp2p-peerstore).

## Swarm 
A [Swarm](https://godoc.org/github.com/libp2p/go-libp2p-swarm) holds connections to Peers and multiplexes from/to each MultiConnection. Each host will read from and write to a [Stream](https://godoc.org/github.com/libp2p/go-libp2p-net#Stream) to communicate with other peers on the network.

# High Level Protocol

1.) Set up a Cumulus peer. If no connection addresses are provided we just wait for incoming connections, otherwise we connect to the target peer.

2.) As soon as we have a stream with another peer we request information about the peers it is connected to so we can connect to them or their peers (recursive strategy). There should be an upper bound on the number of peers we are connected to simultaneously.

3.) Send and receive messages with peers over the network. When a peer leaves we notice the stream has been closed and try to connect to another peer to make up for the loss.

# Connection and Stream Handling
## Connecting to a remote peer
When when make a call like `localpeer.Connect(remotePeerMultiaddr)` we open a stream with a remote peer. This stream then gets passed to a listener that runs as a go routine. The listener routine receives incoming messages over the stream and passes them off to another routine that will respond appropriately based on the type of message we received. 

Requests can be made synchronously or asynchronously using the `Request` function. This function registers a channel on the stream we wish to make the request over. When a response with the same ID as the request we just made is received by the stream's listener it is passed to `handleMessage` which then checks to see which channels are waiting for that response. The response is then sent to the routine that made the original request through the channel it registered. If no response is received within the timeout interval a timeout occurs, and the request must either be made again by the caller of `Request` or be abandoned.

## Remote peer connects to local peer
When a remote peer opens a stream with our local peer the stream is passed to the `Receive` function (or whichever function is registered as the local peer's `StreamHandler`. `Receive` will store the remote peer's `Multiaddr`, add it to the `Subnet` (if it's not full), and start a listener routine to handle incoming messages over the stream.