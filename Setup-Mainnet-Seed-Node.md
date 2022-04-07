# Setup Mainnet Seed Node

For details about how to start the EpiK node, see the documentation [How to join Mainnet](https://github.com/EpiK-Protocol/go-epik/wiki/How-to-join-Mainnet).

## Seed Node Requirements
* Public IP. 
    * After the seed node miner has configured the public IP, it can provide data retrieve service externally, and other miners can pull data from the seed node.
* Higher hardware configurations. 
    * Since the seed nodes need to provide data retrieve services, higher network bandwidth and performance are required.
    * 16 Core cpu
    * 64 GiB RAM
    * 500 GiB SSD(Need m2 with higher iops)
    * 100M bandwidth
    
## Seed Node Benefits

The top 100 miners in each piece of data get double power. Seed nodes can obtain data preferentially and actively start Deal to ensure that data is stored preferentially to obtain double computing power.

## Seed Node Configuration

### Daemon config

The default configuration file is `$EPIK_PATH/config.toml` (when the `EPIK_PATH` environment variable is not configured, the file address is `~/.epik/config.toml`).

The libP2P configuration of nodes in the configuration file is uncommented and modified as follows:

`ListenAddresses` network ports are configured as fixed ports, and the default can be configured as `1347`;

Announceurls changes the `<public_ip>` of the AnnounceAddresses to a node's public network IP.

eg:

	[Libp2p]
	  ListenAddresses = ["/ip4/0.0.0.0/tcp/1347", "/ip6/::/tcp/1347"]
	  AnnounceAddresses = ["/ip4/<public_ip>/tcp/1347"]
	  #  NoAnnounceAddresses = []
	  #  ConnMgrLow = 150
	  #  ConnMgrHigh = 180
	  #  ConnMgrGrace = "20s"
	  #

#### Daemon storage configuration
By default, data is not separated by hot and cold. To support separation, configuration is required:

```
[Chainstore]
   EnableSplitstore = true
   [Chainstore.Splitstore]
     ColdStoreType = "universal"
     HotStoreType = "badger"
     MarkSetType = "map"
     HotStoreMessageRetention = 5
     HotStoreFullGCFrequency = 1
```

If you intend to use the discard coldstore, your also need to add the following:
```
  [Chainstore.Splitstore]
    ColdStoreType = "discard"
```
In general you _should not_ have to use the discard store, unless you
are running a network assistive node (like a bootstrapper or booster)
or have very constrained hardware with not enough disk space to
maintain a coldstore, even with garbage collection. It is also appropriate
for small nodes that are simply watching the chain.

*Warning:* Using the discard store for a general purpose node is discouraged, unless
you really know what you are doing. Use it at your own risk.

### Miner config

The default configuration file is `$EPIK_MINER_PATH/config.toml` (when the `EPIK_MINER_PATH` environment variable is not configured, the file address is `~/.epikminer/config.toml`).

The libP2P configuration of miner in the configuration file is uncommented and modified as follows:

`ListenAddresses` network ports are configured as fixed ports, and the default can be configured as `2458`;

Announceurls changes the `<public_ip>` of the AnnounceAddresses to a node's public network IP.

eg:

	[Libp2p]
	  ListenAddresses = ["/ip4/0.0.0.0/tcp/2458", "/ip6/::/tcp/2458"]
	  AnnounceAddresses = ["/ip4/<public_ip>/tcp/2458"]
	  #  NoAnnounceAddresses = []
	  #  ConnMgrLow = 150
	  #  ConnMgrHigh = 180
	  #  ConnMgrGrace = "20s"
	  #
	
After daemons and Miner have configured public IP addresses, you can query them using commands:

    daemon:
    epik net listen
    /ip4/<public_ip>/tcp/1347/p2p/<id>
    
    miner:
    epik-miner net listen
    /ip4/<public_ip>/tcp/2458/p2p/<id>


## Seed Node Storage
EpiK Miner automatically synchronizes and stores data from across the network. The seed node can import and store files as soon as the domain expert completes the file registration.

### Import Data
Seed nodes can manually import domain expert data.

    epik client import <data_path>
    eg:
    epik client import /root/data/a5b70a18-0720-48b5-977c-fd93c99c8ae8
    Import ID: 1636
    Root: bafykbzaceclvrmfcuhf4gws75rryjbqpiozqklvxmxsgwwy57t32zt4q63il2
    Piece CID: baga6ea4seaqcpixssga2crf24unppfc5ffcwckgp25uhoipuaoiocsv376p5cdy
    Piece Size: 8388608
    Payload Size: 4627803
    
*Notes:The <data_path> can be a `local path` or a `download link`.*

#### Domain expert data import

Data from domain experts is submitted to seed nodes after collection and registration. Seed nodes can provide Daemon's RPC and token to import data.

### Start Deal
Seed nodes can manually start Deal for data storage.

    epik client <data_rootId> <miner_id>

Note:
* <data_rootId>: can be found after data import `Root` property.
* <miner_id>: the seed node miner id. eg:`f01001`

## Trouble shooting

### Daemon chain is not synchronized.
Check the daemon if synced:
    
    epik sync wait
    eg:
    Worker: 504; Base: 0; Target: 0 (diff: 0)
    State: idle; Current Epoch: 0; Todo: 0
    
    Done!
If the seed nodes are not synchronized, there are several reasons:
* Check that the IO of the seed node is good enough. Node synchronization has high requirements on disk performance.
    * Improves disk IOPS of nodes;
    * If the I/O capacity of the seed node is insufficient, you can delete the data import snapshot to improve query performance.
* Check whether the bandwidth of the seed node is sufficient for data transmission. Seed nodes need to provide external data services.
* Check the CPU load of the node. Data encapsulation has high requirements on node performance, which can be reduced by improving CPU performance or installing a graphics card.



### Data import failed
The data import needs to ensure that the local data is registered by the domain expert or the download link can download the data in its entirety.

### Deal start failed
Deal could fail to start for several reasons:
* The default wallet has no enough epk balance;
    * Solution: Make sure your wallet has enough balance
* The data has not been registered by expert;
    * Solution: Check if the expert has registered the data
        `epik expert file list <expert_id>`
* The data has been storaged before this deal start;
    * Solution: Check if the miner have dealed the data.
        `epik client list-deals`
