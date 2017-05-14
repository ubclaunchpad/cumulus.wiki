Welcome to the Cumulus wiki!

# Running Cumulus Host
- Run `go get` to install dependencies 
- Run `go build` to create executable
- Run `./cumulus -p <host port number> -i <host IP address>` to listen for incoming connections from other peers.
- Run `./cumulus -p <host port number> -i <host IP address> -t <multiaddr of peer to connect to>` to connect to an already running peer.
- Pass `-d` to enable debug logging.

# Useful references
- Effective Go: https://golang.org/doc/effective_go.html
- Crypto reference: https://crypto.stanford.edu/~dabo/cryptobook/
- Crypto-currency technical design: http://bitcoinbook.cs.princeton.edu/
- Ethereum: https://github.com/ethereum/
- Bitcoin Protocol: https://en.bitcoin.it/wiki/Protocol_rules