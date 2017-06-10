This page describes the communication protocol between nodes in the Cumulus network.

## Initial Connection
On startup, a new node must be provided with the IP address of another node already on the network. The new node will connect to the given node, join the network, and receive addressing information for other nodes in the network.

## Transactions
At any time, a Cumulus node can broadcast a transaction to its peers. When receiving a broadcast transaction, a node should rebroadcast the transaction to all of its peers who haven't yet broadcast the transaction to it. Each transaction will be broadcast across every edge in the network exactly once.

## Blocks
When a Cumulus node has completed a PoW problem, it creates a new block and broadcasts it to its peers. Similarly to transactions, nodes should relay completed blocks to their peers.

# Message Types

## Request/Response

We can request:
* PeerInfo
* Block (by block number)

## Push

We can push:
* transactions
* blocks
