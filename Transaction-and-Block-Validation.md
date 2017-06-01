Key to any cryptocurrency is the block and transaction validation. Alice must be able to spend her coins, but she must not be allowed to spend them twice. We have devised several rules to validate a `Transaction`.

### Transaction Rules

+ A transaction must reference it's own input block (`Input`) and input transaction (`Hash`). 
> Cumulus coins are immutable; therefore a transaction consumes input coins and produces output coins. A transaction's `Input` is a reference to the `Block` in which it's input currency was generated, a transactions `Hash` is the result of hashing the input transaction itself. If the `Input` block contains no transaction hashing to `Hash`, the transaction is considered invalid.

+ A transaction's inputs must sum to it's outputs, less the transaction fee.

+ A transaction must be signed with the public key of the `Wallet`.

+ A transaction must not appear in the intervening blocks between the `Input` block and the end of the chain (this is a "respend" attack). 
> A transaction `t_0` is invalid if it's `Input` has block number `i` and for all blocks `j > i`, block `j` does not contain a transaction `t` such that `HashSum(t) = HashSum(t_0)`.
