## Transactions
Transactions are verified and valid transfers of tokens from one wallet to one or many other wallets. To be verified, they must be signed by the sender. To be valid, the amount transferred must not exceed the wallet's balance.

```go
// Transaction contains a TxBody and a signature verifying it
type Transaction struct {
	TxBody
	Sig Signature
}

// TxBody contains all relevant information about a transaction
type TxBody struct {
	Sender  Address
	Input   TxHashPointer
	Outputs []TxOutput
}

// TxOutput defines an output to a transaction
type TxOutput struct {
	Amount    uint64
	Recipient Address
}

// TxHashPointer is a reference to a transaction on the blockchain.
type TxHashPointer struct {
	BlockNumber uint32
	Hash        Hash
	Index       uint32
}
```

### CloudBase Transactions
A CloudBase transaction is the first transaction in the list of transactions within a block. It is unique in that it is the transaction that awards a miner with the block reward. The CloudBase transaction conforms to the following properties:
* The sender is set to nil.
* All fields that represent the input to the transaction within the TxHashPointer are set to 0.
* There is only one output in the list of outputs within the transaction.
* The Amount in the output is set to the block reward calculated for that block, and the Recipient is set to the address of the miner that mined that block.
* The signature associated with the transaction is set to nil.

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
The block chain is simply a list of blocks. Since each block contains a hash pointer to the previous block, immutability is preserved.

### Genesis Block
The Genesis block is the first block in the blockchain. The genesis block conforms to the following properties:
* The block number is equal to 0.
* The block is in the 0th position of the blockchain.
* The hash pointer to the last block is equal to 0.
* There is only one transaction in the block, the CloudBase transaction that awards the miner with the block reward.