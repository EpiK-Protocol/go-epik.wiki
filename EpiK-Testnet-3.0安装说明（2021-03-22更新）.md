# EpiK Testnet 3.0安装说明（2021-03-22更新）

#### 1.更新系统依赖库：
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

#### 2.安装Rust编译环境
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

#### 3.安装Golang编译环境
```
wget -c https://golang.org/dl/go1.15.5.linux-amd64.tar.gz -O - | sudo tar -xz -C /usr/local
```
如果编译环境在中国境内，可以配置IPFS和golang的源代理，加速下载：
```
export IPFS_GATEWAY=https://proof-parameters.s3.cn-south-1.jdcloud-oss.com/ipfs/
export GOPROXY=https://goproxy.cn
```

#### 4.下载最新版本Master分支的gk-epik代码
```
git clone https://github.com/EpiK-Protocol/go-epik.git
cd ./go-epik
git pull --release
git submodule update --init
```

#### 5.编译epik,epik-miner,epik-worker
```
make all
sudo make install
```
注：如果在较老的不支持ADX的CPU上运行epik daemon 报错，请在编译代码之前填加如下配置:
```
export CGO_CFLAGS_ALLOW="-D__BLST_PORTABLE__"
export CGO_CFLAGS="-D__BLST_PORTABLE__"
```

#### 6.检查epik安装状态
```
epik version
```
正确返回:
```
Daemon:  1.x.x
Local: epik version 1.x.x
```

重置epik,epikminer数据目录:
```
rm -rf ~/.epik
rm -rf ~/.epikminer
```
至此，epik的编译工作完成，下一步可以开始启动epik节点和矿机。

#### 7.启动epik daemon
```
epik daemon
```
附:
* 启动 epik 守护进程，建议让 epik 守护进程在后台保持运行，因此可以使用 screen，screen 是一个窗口管理工具，可以让 Linux 窗口保持在后台运行，通过以下命令安装和在后台保持运行 epik 守护进程:
```
apt install screen 
screen -S epik
epik daemon
```
守护进程启动后，按下 CTRL+A+D 来退出当前窗体。之后可以使用 screen -ls 来查看后台窗体列表，screen –r epik 来进入守护进程窗口。
* 通过nohup在后台启动epik daemon:
```
nohup epik daemon &
```
* 通过nohup在后台启动epik daemon并写出日志到磁盘:
```
nohup epik daemon > {filename} &
```
* 设置epik log级别（建议将epik log设置成warn，可以有效减少日志占用空间）:
```
epik log set-level warn
```

#### 8.查看epik daemon同步状态
```
epik sync wait
```
当epik daemon区块同步完成，会显示如下信息:
```
Worker: xxxx; Base: xxxxx; Target: xxxxx (diff: x)
State: complete;; Current Epoch: xxxxx; Todo: x
Validated xx messages (x per second)

Done!
```
至止epik daemon启动完成，可以正常使用钱包，转账，查询等epik功能。

#### 9.配置epik daemon
epik daemon正常启动后，会自动生成~/.epik/目录，同时在该目录下生成epik daemon的配置文件，api token等，用文本编辑器打开配置文件:
```
vim ~/.epik/config.toml
```
初次启动节点后会生成默认的配置文件，默认配置文件为$EPIK_PATH/config.toml（未配置EPIK_PATH环境变量时文件地址为~/.epik/config.toml）。

在配置文件中将节点的libp2p配置取消注释并做如下修改： ListenAddresses的网络端口配置为固定端口，默认可配置为1347； AnnounceAddresses的public_ip改为节点的公网IP。
```
# Default config:
[API]
#epik daemon rpc监听端口
#  ListenAddress = "/ip4/127.0.0.1/tcp/1234/http"
#远程访问epik daemon rpc的地址
#  RemoteListenAddress = ""         
#rpc超时时间                    
#  Timeout = "30s"                                      
#
[Libp2p]
#Libp2p外网监听端口和IP限制
#  ListenAddresses = ["/ip4/0.0.0.0/tcp/2345", "/ip6/::/tcp/2345"]
#Libp2p外网声明IP地址,通过路由器端口映射的外网IP，需要配置好IP和外网映射端口
#  AnnounceAddresses = ["/ip4/外网IP/tcp/2345"]
#  NoAnnounceAddresses = []
#  ConnMgrLow = 150
#  ConnMgrHigh = 180
#  ConnMgrGrace = "20s"
...
```
修改config.toml后，需要手动重启epik daemon:
```
epik daemon stop
epik daemon
```
后台启动epik daemon，请参照第7步。

现在开始启动epik miner！
#### 10.导入钱包账号
* 命令行导入(用钱包的私钥替换下面的{privatekey})
```
epik wallet import
>{privatekey}
```
* 私钥文件导入(用钱包私钥的文件路径替换下面的{filename})
```
epik wallet import {filename}
```
* 导入后查看钱包装态
```
epik wallet list
```
```
Address                                                                                 Balance                         Nonce  Default    
f3qa5jf5g6zbdb4fmcpq22z6bsak5d2mxstsjwf72fsdq3jotnyum5czdxfrrw3w67toj3bcqdndydjhuxg37a  2002 EPK     1               X
```
钱包导入成功，余额2002EPK。

#### 11.初始化epik miner
* 使用Default钱包账号init:
```
epik-miner init --nosync
```
* 指定钱包账号init(使用钱包地址替换{address}):
```
epik-miner init --nosync --owner {address}
```
* 指定该钱包已创建过的Actor(使用钱包地址替换{address},使用MinerID替换{MinerID}):
```
epik-miner init --nosync --owner {address} --actor {MinerID}
```
等待执行Miner初始化交易:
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
5个块确认后（预估时间3-4分钟）会输出创建成功信息:
```
2021-03-22T15:16:14.576+0800    INFO    main    epik-storage-miner/init.go:717  New miners address is: f024720 (f2ioja6wfmddymjgkqkdnxznroyta4p4ke5yrufuq)
2021-03-22T15:16:14.576+0800    INFO    main    epik-storage-miner/init.go:530  Created new miner: f024720
2021-03-22T15:16:14.603+0800    INFO    main    epik-storage-miner/init.go:266  Miner successfully created, you can now start it with 'epik-miner run'
```
这里请记录下该Miner的MinerID(f024720),方便重新安装时找回Actor。
至此，epik miner完成初始化。

#### 13.配置Miner
初始化矿工节点后会生成默认的配置文件，默认配置文件为$EPIK_MINER_PATH/config.toml（未配置EPIK_MINER_PATH环境变量时文件地址为~/.epikminer/config.toml）。

在配置文件中将节点的libp2p配置取消注释并做如下修改： ListenAddresses的网络端口配置为固定端口，默认可配置为2458； AnnounceAddresses的public_ip改为节点的公网IP。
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
#### 14.启动Miner
```
epik-miner run --nosync
```
>矿工可以使用下面的命令修改矿工收益地址，从而避免私钥泄漏
```
# {Coinbase}为指定的收益地址
epik-miner actor set-coinbase --really-do-it {Coinbase}
```

#### 15.质押Miner
每个miner需要质押足够数量的1000EPK才能获得算力参与出块，这里会使用上一步得到的MinerID，可以通过--from指定转账使用的钱包地址。
```
epik client mining-pledge add [--from=<address>] {MinerID} 1000EPK
```
出质人可以随时提出自己质押的那部分代币，如果质押余额低于1000EPK则立即失去所有算力。
```
epik client mining-pledge withdraw [--from=<address>] {MinerID} 301.9EPK
```

#### 16.访问流量质押
矿工需要通过质押EPK获取每日可读取流量（10Mb/EPK/DAY），用于从其它矿工获取文件，文件获取仅消耗每日流量额度，不消耗EPK，流量额度每天会重置，未质押流量的Miner无法同步数据文件，无法生成有效算力，建议最低质押100EPK以上，推荐质押1000EPK。
* 质押流量
```
epik client retrieve-pledge [--from=<address>] 95.5EPK
```
* 解除质押流量
```
epik client retrieve-apply [--from=<address>] 95.5EPK
```
解除质押的EPK，需要3天冷却期，到期后EPK会立该退回到Miner账号，并且立刻失去流量额度。
* 提取已解锁质押EPK
```
epik client retrieve-withdraw [--from=<address>] 95.5epk
```

#### 17.查看矿机运行状态
```
epik-miner info
```

单矿机配置步骤到此结束，需要配置单epik daemon对多miner的情况接接着往下看。

注意事项：
* 钱包账号由epik daemon管理，绑定在同一个epik daemon上的矿机，如果有账号隔离需求，请仅使用单机配置方式。
* Miner到epik daemon需要保持网络畅通，一般通过内网互联。
* 该方案可以节省epik daemon同步区块的流量和存储，但Miner仍然需要外网IP和带宽，用于同步数据文件。

操作步骤如下:

#### 1.修改epik daemon配置

在上面第9步，修改~/.epik/config.toml文件的ReoteListenAddress，允许:
```
# Default config:
[API]
#epik daemon rpc监听端口
#  ListenAddress = "/ip4/0.0.0.0/tcp/1234/http"
#远程访问epik daemon rpc的地址
#  RemoteListenAddress = "/ip4/0.0.0.0/tcp/1234/http"         
#rpc超时时间                    
#  Timeout = "30s"                                      
#
```
查看epik daemon API的访问token
```
cat ~/.epik/token
```

#### 2.配置epik daemon API地址
在上面第14步启动Miner之前，指定epik daemon的API远程地址
```
export FULLNODE_API_INFO=<api_token>:/ip4/<epik_daemon_ip>/tcp/<epik_daemon_port>/http
```
正常启动Miner