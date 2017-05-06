Welcome to the Cumulus wiki!

# Running Cumulus Host
- Run `go get` to install dependencies 
- Run `go build` to create executable
- Run `./cumulus -p <host port number> -i <public IP address>` to listen for incoming connections from other peers.
 
OR

Run `./cumulus -p <host port number> -i <public IP address> -t <multiaddr of peer to connect to>` to connect to an already running peer.