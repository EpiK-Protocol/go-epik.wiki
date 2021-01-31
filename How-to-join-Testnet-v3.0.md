# Testnet reset 

## Setup node
For miners not participating in the Testnet, follow the [how to join Testnet v1.0](https://github.com/EpiK-Protocol/go-epik/wiki/How-to-join-Testnet-v1.0) for environmental configuration and node installation

Update the latest code from the Testnet node code to the master branch, and compile the node:

	make all
	sudo make install

## Reset the test network data
### Delete history test data
Nodes that have participated in the Testnet v1.0 need to reinitialize the miner after deleting the Testnet data.
Delete existing Testnet data:

	rm -rf ~/.epik
	rm -rf ~/. epikminer
	
The node with `EPIK_PATH`, `EPIK_STORAGE_PATH` is set in the environment variable. The node data is stored under the corresponding path, and the corresponding folder is deleted:

	rm -rf $EPIK_PATH
	rm -rf $EPIK_STORAGE_PATH

### Node configuration
The default configuration file is ``$EPIK_PATH/config.toml` (when the `EPIK_PATH` environment variable is not configured, the file address is `~/.epik/config.toml`).

The libP2P configuration of nodes in the configuration file is uncommented and modified as follows:

`ListenAddresses` network ports are configured as fixed ports, and the default can be configured as `1347`;

Announceurls changes the `public_ip` of the AnnounceAddresses to a node's public network IP.

eg:

		[Libp2p]
		   ListenAddresses = ["/ip4/0.0.0.0/tcp/1347", "/ip6/::/tcp/1347"]
	   AnnounceAddresses = ["/ip4/public_ip/tcp/1347"]
		#  NoAnnounceAddresses = []
		#  ConnMgrLow = 150
		#  ConnMgrHigh = 180
		#  ConnMgrGrace = "20s"
		#
	
You need to restart the node after changing the configuration.

### Miner staking

Add enough mining collateral for each miner

```
epik-miner actor add-pledge 1000epk [--from=<pledgor address>]
```

Withdraw mining collateral belonging to the pledgor

```
epik-miner actor withdraw-pledge 1000epk [--from=<pledgor address>]
```

## Join the Testnet
Recreate the miner according to the document [how to join Testnet v1.0](https://github.com/EpiK-Protocol/go-epik/wiki/How-to-join-Testnet-v1.0) and start the node.
