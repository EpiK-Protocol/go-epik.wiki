# EpiK Testnet 3.0 Installation Guide(updated 2021-03-22)

#### 1. Update System Dependencies
* Arch:
```
sudo pacman -Syu opencl-icd-loader gcc git bzr jq pkg-config opencl-icd-loader opencl-headers hwloc
```
* Ubuntu/Debian:
```
sudo apt install mesa-opencl-icd ocl-icd-opencl-dev gcc git bzr jq pkg-config curl clang build-essential hwloc libhwloc-dev wget -y && sudo apt upgrade -y
```
* Fedora:
```
sudo dnf -y install gcc make git bzr jq pkgconfig mesa-libOpenCL mesa-libOpenCL-devel opencl-headers ocl-icd ocl-icd-devel clang llvm wget hwloc libhwloc-dev
```
* OpenSUSE:
```
sudo zypper in gcc git jq make libOpenCL1 opencl-headers ocl-icd-devel clang llvm hwloc && sudo ln -s /usr/lib64/libOpenCL.so.1 /usr/lib64/libOpenCL.so
```
* Amazon Linux 2:
```
sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm; sudo yum install -y git gcc bzr jq pkgconfig clang llvm mesa-libGL-devel opencl-headers ocl-icd ocl-icd-devel hwloc-devel
```
* MacOS:
```
brew install go bzr jq pkg-config rustup hwloc
```

#### 2. Setup Rust Compilation Environment
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

#### 3. Setup Golang Compilation Environment
```
wget -c https://golang.org/dl/go1.15.5.linux-amd64.tar.gz -O - | sudo tar -xz -C /usr/local
```
If compilation environment in China mainland, you could configure the source agent of IPFS and Golang to speed up the downloading:
```
export IPFS_GATEWAY=https://proof-parameters.s3.cn-south-1.jdcloud-oss.com/ipfs/
export GOPROXY=https://goproxy.cn
```

#### 4. Download the Latest Version of go-epik code of Master Branch
```
git clone https://github.com/EpiK-Protocol/go-epik.git
cd ./go-epik
git pull --release
git submodule update --init
```

#### 5. Compile epik,epik-miner,epik-worker
```
make all
sudo make install
```
Noted: if error reported when running epik daemon on older CPD that does not support ADX, please add the following configuration before compiling the code:

```
export CGO_CFLAGS_ALLOW="-D__BLST_PORTABLE__"
export CGO_CFLAGS="-D__BLST_PORTABLE__"
```

#### 6. Check the Installation Status of epik
```
epik version
```
If success, return:
```
Daemon:  1.x.x
Local: epik version 1.x.x
```

Reset epik, epikminer data catalogs:
```
rm -rf ~/.epik
rm -rf ~/.epikminer
```
At this point, the compilation of epik is done. The epik node and mining machine can be started in the next step.

#### 7. Run epik daemon
```
epik daemon
```
Noted:
* Start `epik daemon`. It is recommended to keep the epik daemon running in the background, so you can see the **Screen**. **Screen** is a window management tool that keeps Linux window running in the background. Install and keep it running in the background with the following command:
```
apt install screen 
screen -S epik
epik daemon
```
After the daemon is started, press `CTRL+A+D` to exit the current window. After that, you can use `screen -ls` to view the list of background windows, and `screen -r epik` to enter the daemon window.
* Start epik daemon in the background through nohup:
```
nohup epik daemon &
```
* Start `epik daemon` in the background through `nohup` and write the log to disk:
```
nohup epik daemon > {filename} &
```
* Set the `epik log level` (it is recommended to set epik log to `warn`, which can effectively reduce the space occupied by the log):
```
epik log set-level warn
```

#### 8. Check the Sync Status of epik daemon
```
epik sync wait
```
When the `epik daemon` block is synchronized, the following information will be displayed:
```
Worker: xxxx; Base: xxxxx; Target: xxxxx (diff: x)
State: complete;; Current Epoch: xxxxx; Todo: x
Validated xx messages (x per second)

Done!
```
Now the epik daemon initiation is done. The epik functions such as wallet, transfer, and query are available.

#### 9. Configure epik daemon
After the epik daemon starts, it will automatically generate the `~/.epik/` directory, and at the same time generate the `epik daemon` configuration file, `api token`, etc. in this directory. Open the configuration file with a text editor:
```
vim ~/.epik/config.toml
```
After starting the node for the first time, a default configuration file will be generated. The default configuration file is `$EPIK_PATH/config.toml` (the file address is `~/.epik/config.toml` when the `EPIK_PATH` environment variable is not configured).

Uncomment the `libp2p` configuration of the node in the configuration file and make the following modifications:  configure the network port of `ListenAddresses` as a fixed port, which can be configured as 1347 by default; change the `public_ip` of `AnnounceAddresses`  to the public network IP of the node.
```
# Default config:
[API]
#epik daemon rpc Listening Port
#  ListenAddress = "/ip4/127.0.0.1/tcp/1234/http"
#remote access to the address of epik daemon rpc
#  RemoteListenAddress = ""         
#rpc time out                    
#  Timeout = "30s"                                      
#
[Libp2p]
#Libp2p external network listening port and IP restrictions
#  ListenAddresses = ["/ip4/0.0.0.0/tcp/2345", "/ip6/::/tcp/2345"]
#Libp2p the external network declares the IP address. For external network IP mapped by router port, you need to configure the IP and the external network mapping port.
#  AnnounceAddresses = ["/ip4/External Network IP/tcp/2345"]
#  NoAnnounceAddresses = []
#  ConnMgrLow = 150
#  ConnMgrHigh = 180
#  ConnMgrGrace = "20s"
...
```
After modified `config.toml`, need to restart `epik daemon` manually.
```
epik daemon stop
epik daemon
```
Start `epik daemon` in the background, please refer to step 7.

Now let's start the `epik miner`!
#### 10. Import Wallet Account
* Command line import (replace `{privatekey}` below with the wallet's private key)
```
epik wallet import
>{privatekey}
```
* Import the private key file (replace the following `{filename}` with the file path of the wallet private key)
```
epik wallet import {filename}
```
* Check the wallet status after importing
```
epik wallet list
```
```
Address                                                                                 Balance                         Nonce  Default    
f3qa5jf5g6zbdb4fmcpq22z6bsak5d2mxstsjwf72fsdq3jotnyum5czdxfrrw3w67toj3bcqdndydjhuxg37a  2002 EPK     1               X
```
Wallet imported success. The balance is 2002 EPK.

#### 11. Initialize epik miner
* Use Default wallet account `init`:
```
epik-miner init --nosync
```
* Specify wallet account init (replace `(address)` with wallet address):
```
epik-miner init --nosync --owner {address}
```
* Specify the Actor that has been created by the wallet (replace (address) with `the wallet address`, and replace (MinerID) with `MinerID`):
```
epik-miner init --nosync --owner {address} --actor {MinerID}
```
Wait for the execution of the Miner initialization transaction:
```
2021-03-22T15:11:32.752+0800    INFO    main    epik-storage-miner/init.go:150  Trying to connect to full node RPC
2021-03-22T15:11:32.755+0800    INFO    main    epik-storage-miner/init.go:158  Checking full node sync status
2021-03-22T15:11:32.755+0800    INFO    main    epik-storage-miner/init.go:166  Checking if repo exists
2021-03-22T15:11:32.755+0800    INFO    main    epik-storage-miner/init.go:182  Checking full node version
2021-03-22T15:11:32.757+0800    INFO    main    epik-storage-miner/init.go:193  Initializing repo
2021-03-22T15:11:32.757+0800    INFO    repo    repo/fsrepo.go:120      Initializing repo at '/Users/rainer/.epikminer'
2021-03-22T15:11:32.758+0800    INFO    main    epik-storage-miner/init.go:407  Initializing libp2p identity
2021-03-22T15:11:32.815+0800    INFO    badger  v2@v2.2007.2/levels.go:183      All 0 tables opened in 0s

2021-03-22T15:11:32.859+0800    INFO    badger  v2@v2.2007.2/levels.go:183      All 0 tables opened in 0s

2021-03-22T15:11:33.025+0800    INFO    main    epik-storage-miner/init.go:700  Pushed CreateMiner message: bafy2bzacecv5ox7tu67qd3rrnsyqw6af5ylrkrhfdofjarjuy2zqvmp3oyizu
2021-03-22T15:11:33.025+0800    INFO    main    epik-storage-miner/init.go:701  Waiting for confirmation
```
After 5 blocks are confirmed (estimated time 3-4 minutes), a successful creation message will be displayed:
```
2021-03-22T15:16:14.576+0800    INFO    main    epik-storage-miner/init.go:717  New miners address is: f024720 (f2ioja6wfmddymjgkqkdnxznroyta4p4ke5yrufuq)
2021-03-22T15:16:14.576+0800    INFO    main    epik-storage-miner/init.go:530  Created new miner: f024720
2021-03-22T15:16:14.603+0800    INFO    main    epik-storage-miner/init.go:266  Miner successfully created, you can now start it with 'epik-miner run'
```
Please note down the MinerID (f024720) of the Miner here, so that you can retrieve the Actor when you reinstall it.
At this point, epik miner is initialized.

#### 13. Configure Miner
After initializing the miner node, the default configuration file will be generated. The default configuration file is `$EPIK_MINER_PATH/config.toml` (the file address is `~/.epikminer/config.toml` when the `EPIK_MINER_PATH` environment variable is not configured).

Uncomment the `libp2p` configuration of the node in the configuration file and make the following modifications: configure the network port of` ListenAddresses`  as a fixed port, which can be configured as 2458 by default; change the `public_ip` of `AnnounceAddresses`  to the public network IP of the node.

```
[Libp2p]
ListenAddresses = ["/ip4/0.0.0.0/tcp/2458", "/ip6/::/tcp/2458"]
AnnounceAddresses = ["/ip4/public_ip/tcp/2458"]
#  NoAnnounceAddresses = []
#  ConnMgrLow = 150
#  ConnMgrHigh = 180
#  ConnMgrGrace = "20s"
#
```
#### 14. Run Miner
```
epik-miner run --nosync
```

#### 15. Pledge Miner
Each miner needs to pledge a sufficient amount of 1000EPK to obtain computing power to participate in block production. In this step, the `MinerID` obtained in the previous step will be used, and the wallet address used for transfer can be specified by` --from`.

```
epik client mining-pledge add [--from=<address>] {MinerID} 1000EPK
```
The pledger can withdraw the tokens he pledged at any time. If the pledge balance is less than 1000 EPK, he will immediately lose all computing power.

```
epik client mining-pledge withdraw [--from=<address>] {MinerID} 301.9EPK
```

#### 16. Daily Traffic Pledge 
Miners need to pledge EPK to obtain daily traffic (10Mb/EPK/DAY) to access files from other miners. File acquisition only consumes daily traffic quota and does not consume EPK. The traffic quota will be reset every day. Miner without traffic pledge cannot synchronize data files and cannot generate effective computing power. It is recommended to pledge at least 100EPK or more, and it is recommended to pledge 1000EPK.

* Pledge traffic
```
epik client retrieve-pledge [--from=<address>] 95.5EPK
```
* Retrieve pledge traffic
```
epik client retrieve-apply [--from=<address>] 95.5EPK
```
The release of the pledged EPK requires a cooling-off period of 3 days. After the expiration, the EPK will be immediately returned to the Miner account and the traffic quota will be lost immediately.

* Retrieve unlocked pledged EPK
```
epik client retrieve-withdraw [--from=<address>] 95.5epk
```

#### 17. Check the Operating Status of the Miner
```
epik-miner info
```

This is all for single miner configuration. If need to configure a single daemon for multiple miners please read below.

Reminders:
* The wallet account is managed by the epik daemon and is bound to the miner on the same epik daemon. If there is an account isolation requirement, please use the stand-alone configuration only.
* Maintain the network connection between Miner and epik - usually through the intranet interconnection.
* The solution can save the traffic and storage of the epik daemon when synchronizing block, but Miner still needs the external network IP and bandwidth to synchronize data files.

The steps are as follows:

#### 1. Modify epik daemon configuration

In step 9 above, modify the `ReoteListenAddress` in the `~/.epik/config.toml` file to allow:
```
# Default config:
[API]
#epik daemon rpc Listening Port
#  ListenAddress = "/ip4/127.0.0.1/tcp/1234/http"
#Remote access the address of epik daemon rcp
#  RemoteListenAddress = ["/ip4/0.0.0.0/tcp/1234","/ip6/:::/tcp/1234"]         
#rpc time out                  
#  Timeout = "30s"                                      
#
```
View the access token of the `epik daemon API`
```
cat ~/.epik/token
```

#### 2. Configure epik daemon API address
Before running Miner in step 14 above, specify the API remote address of epik daemon
```
export FULLNODE_API_INFO=<api_token>:/ip4/<epik_daemon_ip>/tcp/<epik_daemon_port>/http
```
Run Miner