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

# Messages
```Go
// Message types
const (
	// Send the multiaddress of a peer to another peer
	PeerInfo = iota
	// Request addressess of peers in the remote peer's subnet
	RequestPeerInfo = iota
	// Send information about a block that was just hashed
	NewBlock = iota
	// Request chunk of the blockchain from peer
	RequestChunk = iota
	// Advertise that we have a chunk of the blockchain
	AdvertiseChunk = iota
	// Send information about a new transaction to another peer
	Transaction = iota
)

// Message is a container for information and its type that is
// sent between Cumulus peers.
type Message struct {
	msgType int
	content []byte
}

// New returns a pointer to a message initialized with a byte array
// of content and a message type, or an error if the type is not one
// of those defined above.
func New(c []byte, t int) (*Message, error)
```

# Subnets
```Go
// Subnet represents the set of peers a peer is connected to at any given time
type Subnet struct {
	peers    map[ma.Multiaddr]net.Stream
	maxPeers uint16
	numPeers uint16
}

// New returns a pointer to an empty Subnet with the given maxPeers.
func New(maxPeers uint16) *Subnet

// AddPeer adds a peer's multiaddress and the corresponding stream between the
// local peer and the remote peer to the subnet. If the subnet is already
// full, or the multiaddress is not valid, returns error.
func (sn *Subnet) AddPeer(mAddr ma.Multiaddr, stream net.Stream) error

// RemovePeer removes the mapping with the key mAddr from the subnet if it
// exists.
func (sn *Subnet) RemovePeer(mAddr ma.Multiaddr)

// isFull returns true if the number of peers in the sunbet is at or over the
// limit set for that subnet, otherwise returns false.
func (sn *Subnet) isFull() bool

// Multiaddrs returns a list of all multiaddresses contined in this subnet
func (sn *Subnet) Multiaddrs() []ma.Multiaddr

// Broadcast sends information to all peers we are currently connected to
func (sn *Subnet) Broadcast(m msg.Message) error

// Listen listens to all peers we are currently connected to
// Call appropriate routines in response to new messages
func (sn *Subnet) Listen()
```
