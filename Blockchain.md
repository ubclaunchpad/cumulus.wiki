This page is for high-level design of the blockchain.

## Transactions
Transactions are verified and valid transfers of tokens from one wallet to one or many other wallets. To be verified, they must be signed by the sender. To be valid, the amount transferred must not exceed the wallet's balance.

```go
type Transaction struct {
  input Wallet
  outputs []Output
  fee int64
}

type Output struct {
  Wallet
  quantity int64
}

type SignedTransaction struct {
  Transaction
  id crypto.Hash
}
```

## Wallet
A wallet is simply a public/private key-pair. The public key is used as the wallet ID, the private key must be kept private and is used to sign transactions.

```go
type Wallet crypto.PublicKey
```

## Block
A block is a set of transactions and a header. The header contains the following fields:
* A block number representing the block's position in the Blockchain.
* A hash pointer to the previous block in the Blockchain.
* The target, which is the number that the proof of work function must hash a number less than.
* The current time represented as the number of seconds elapsed since January 1, 1970 UTC.
* A nonce, which is incremented by 1 upon each iteration of the proof of work function.
* An extra data byte array that can be filled with any data the miner wishes to include.

```go
// BlockHeader contains metadata about a block
type BlockHeader struct {
	// BlockNumber is the position of the block within the blockchain
	BlockNumber uint32
	// LastBlock is the hash of the previous block
	LastBlock Hash
	// Target is the current target
	Target Hash
	// Time is represented as the number of seconds elapsed
	// since January 1, 1970 UTC. It increments every second when mining.
	Time uint32
	// Nonce starts at 0 and increments by 1 for every hash when mining
	Nonce uint64
	// ExtraData is an extra field that can be filled with arbitrary data to
	// be stored in the block
	ExtraData []byte
}

// Block represents a block in the blockchain. Contains transactions and header metadata.
type Block struct {
	BlockHeader
	Transactions []*Transaction
}
```

## Blockchain
The block chain is simply a list of blocks. Since each block contains a hash pointer to the previous block, immutability is preserved. To increase validation time of individual blocks, we use a Merkle tree structure where the blocks are the leaves and each intermediary node contains a hash pointer to its children. This allows O(log(n)) block verification.