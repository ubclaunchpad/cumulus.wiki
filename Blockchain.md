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
A block is a set of transactions and a header. The header contains a hash pointer to the previous block, the solution to that block's PoW puzzle, a PoW puzzle for the next block, and the miner's wallet.

```go
type Block struct {
  timeStamp time.Time
  miner Wallet
  lastBlock crypto.Hash
  puzzleSol PuzzleSolution
  nextPuzzle Puzzle
  transactions []Transaction
}

type Puzzle struct { ... } // not sure yet

type PuzzleSolution struct { ... } // not sure yet
```

## Blockchain
The block chain is simply a list of blocks. Since each block contains a hash pointer to the previous block, immutability is preserved. To increase validation time of individual blocks, we use a Merkle tree structure where the blocks are the leaves and each intermediary node contains a hash pointer to its children. This allows O(log(n)) block verification.