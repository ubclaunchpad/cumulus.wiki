# Consensus

# Current

# Errors

Different errors are returned from 
```go
func VerifyTransaction(bc *blockchain.BlockChain, t *blockchain.Transaction) (bool, TransactionCode) {
```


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
