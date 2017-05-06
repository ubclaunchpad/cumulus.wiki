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

## Creating a new host
To create a new host call 
```
cumuluspeer.MakeBasicHost(<public IP of host>, <a port number of your chosing>)
``` 
Note that passing a negative port number here will cause the port number to wrap around and will still produce a valid host with a valid port number.
