# Consensus

Consensus contains functions used to verify transactions, CloudBase transactions, Blocks, and Genesis Blocks are valid. If these structures do not conform to the consensus rules of cumulus, the functions return false and an error code describing the error associated with the invalid structure. If they do conform to the consensus rules of Cumulus, the functions return true and the error code is equal to 0.

```go
func VerifyTransaction(bc *blockchain.BlockChain, t *blockchain.Transaction) (bool, TransactionCode)
```
```go
func VerifyCloudBase(bc *blockchain.BlockChain, t *blockchain.Transaction) (bool, CloudBaseTransactionCode)
```
```go
func VerifyGenesisBlock(bc *blockchain.BlockChain, gb *blockchain.Block) (bool, GenesisBlockCode)
```
```go
func VerifyBlock(bc *blockchain.BlockChain, b *blockchain.Block) (bool, BlockCode)
```

# Current

# Errors

```go
// TransactionCode is returned from ValidTransaction.
type TransactionCode uint32

// CloudBaseTransactionCode is returned from ValidCloudBaseTransaction.
type CloudBaseTransactionCode uint32

// GenesisBlockCode is returned from ValidGenesisBlock.
type GenesisBlockCode uint32

// BlockCode is returned from ValidBlock.
type BlockCode uint32
```
