This page is for discussing and laying out the PoW system in Cumulus. The goal is to develop a PoW system that:
* demonstrates computational work
* computes something orthogonally useful in the process

## Ideas
* protein folding
* self-avoiding random walks
* twin primes

## Requirements
* must be easy to find a sufficiently difficult problem in the domain
* each problem must have an easily computable difficulty
* each problem must be independent of each other problem, and having the solution to one problem must not decrease the difficulty of solving any other problem
* each problem must be parametrizable so that it is unfeasible to compute solutions in advance without knowing the parameters
* a solution must be easily verifiable
* a solution must be representable with few bits relative to the size of a block
* solution time must be non-deterministic

