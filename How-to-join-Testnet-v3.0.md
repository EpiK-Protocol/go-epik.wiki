# Testnet reset 

## Setup node
For miners not participating in the Testnet, follow the [how to join Testnet v1.0](https://github.com/EpiK-Protocol/go-epik/wiki/How-to-join-Testnet-v1.0) for environmental configuration and node installation

Update the latest code from the Testnet node code to the master branch, and compile the node:

* Update dependency

```
#ubuntu
sudo apt update
sudo apt install mesa-opencl-icd ocl-icd-opencl-dev gcc git bzr jq pkg-config curl clang build-essential hwloc libhwloc-dev wget -y 
sudo apt upgrade -y

#macOS
brew install go bzr jq pkg-config rustup hwloc

```

* Update code

```
git pull --rebase
git submodule update --init
```	
* Build node

```
make all
sudo make install
```


## Reset the test network data
### Delete history test data
Nodes that have participated in the Testnet v1.0 need to reinitialize the miner after deleting the Testnet data.
Delete existing Testnet data:

	rm -rf ~/.epik
	rm -rf ~/. epikminer
	
The node with `EPIK_PATH`, `EPIK_STORAGE_PATH` is set in the environment variable. The node data is stored under the corresponding path, and the corresponding folder is deleted:

	rm -rf $EPIK_PATH
	rm -rf $EPIK_STORAGE_PATH

## Join the Testnet

### 1 Node Configuration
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


### 2 Launch Node
Launch epik daemon firstly via screen.

```bash
apt install screen 
screen -S epik
epik daemon
```

### 3 Import Wallet

Download the [EpiK Portal](https://www.epik-protocol.io/wallet) wallet, and create an account. Click the wallet name at the top left corner to get the tEPK private key, import the wallet on the node by following instructions:

```bash
screen -S verify
./epik wallet import /path/to/epik/private_key
```
### 4 Create Miner

```bash
epik-miner init --nosync
```

Find your miner ID

![](https://github.com/EpiK-Protocol/go-epik/blob/master/documentation/images/create_miner.png)


### 5 Miner Configuration
The miner's default configuration file is ``$EPIK_MINER_PATH/config.toml` (when the `EPIK_MINER_PATH` environment variable is not configured, the file address is `~/.epikminer/config.toml`).

The libP2P configuration of nodes in the configuration file is uncommented and modified as follows:

`ListenAddresses` network ports are configured as fixed ports, and the default can be configured as `2458`;

Announceurls changes the `public_ip` of the AnnounceAddresses to a node's public network IP.

eg:

	[Libp2p]
	  ListenAddresses = ["/ip4/0.0.0.0/tcp/2458", "/ip6/::/tcp/2458"]
	  AnnounceAddresses = ["/ip4/public_ip/tcp/2458"]
	  #  NoAnnounceAddresses = []
	  #  ConnMgrLow = 150
	  #  ConnMgrHigh = 180
	  #  ConnMgrGrace = "20s"
	  #


### 6 Start Mining

```bash
epik-miner run --nosync
```

### 7 Pledge for Mining

Add enough mining collateral for each miner, at least **1000tEPK**.
> fxxxxx - miner address
```bash
epik client mining-pledge add [--from=<address>] fxxxxx 1000epk
```

Withdraw mining collateral belonging to the pledgor. Miner will lose all power if remaining collateral is less than **1000tEPK**.
> fxxxxx - miner address
```
epik client mining-pledge withdraw [--from=<address>] fxxxxx 301.9epk
```

### 8 Pledge for Retrieval

Retrieving data from remote miners requires collateral for traffic. Retrieval doesn't cost any tEPK.

* Add

Any amount is OK, 1 tEPK 10 MiB a day, refreshed the next day.

```bash
epik client retrieve-pledge [--from=<address>] 95.5epk
```

* Apply for withdrawal

1) Withdrawable in 3 days. 
2) Lose traffic immediately.

```bash
epik client retrieve-apply [--from=<address>] 95.5epk
```

* Withdraw

```bash
epik client retrieve-withdraw [--from=<address>] 95.5epk
```

## Restart Nodes

You need to restart the node after changing the configuration.

```bash
#start node
epik daemon

#start miner
epik-miner run --nosync
```