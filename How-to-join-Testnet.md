#### 1. System Requirements

EpiK Protocol supports Linux and MacOS now. At least 8GB RAM is required. This article will describe how to join EpiK Protocol Test step by step on Ubuntu18.04.

##### 1.1 Hardware

EpiK Protocol supports sector size with 512MB, 32GB and 64GB. An available miner should provide at least 2GB storage space. In this article, we use the device with 8 cores, 16GB RAM and 2TB storage space.

##### 1.2 Dependency

EpiK Protocol is dependent by:
- go (1.14)
- gcc (7.4.0 or higher)
- git (version 2 or higher)
- bzr (some go dependency needs this)
- jq
- pkg-config
- opencl-icd-loader
- opencl driver (like nvidia-opencl on arch) (for GPU acceleration)
- opencl-headers (build)
- rustup (proofs build)
- llvm (proofs build)
- clang (proofs build)

Install the dependencies on Ubuntu：
```bash
sudo apt update
sudo apt install mesa-opencl-icd ocl-icd-opencl-dev gcc git bzr jq pkg-config curl
sudo apt upgrade
```
Go环境安装请参考官方安装文档。

#### 2 编译安装

##### 2.1 下载代码

```bash
git clone https://github.com/EpiK-Protocol/go-epik.git
cd go-epik/
```

##### 2.2 编译安装

```bash
make all 
sudo make install
```

如果安装过程中出现错误，很可能是因为网络原因，可能需要连接一个VPN才能解决。
安装epik后，你可以直接在命令行中输入epik命令来查看使用说明。

#### 3 加入测试网

##### 3.1 启动节点

首先启动epik守护进程，建议让epik守护进程在后台保持运行，因此可以使用screen，screen是一个窗口管理工具，可以让Linux窗口保持在后台运行，通过以下命令安装和在后台保持运行epik守护进行：

```bash
apt install screen 
screen -S epik
epik daemon
```

守护进程启动后，按下CTRL+A+D来退出当前窗体。之后可以使用screen -ls来查看后台窗体列表，screen –r epik来进入守护进程窗体。

##### 3.2 连接节点

在同步的时候发现自动同步失败，无法获取可用节点的时候可以手动连接节点：
```bash
epik net connect {PEER_ADDR}
```
{PEER_ADDR} 指的是节点连接地址，如 

```bash
/ip4/119.33.53.66/tcp/37103/p2p/12D3KooWNvqwb1gbgMNLFXtMAXP3ZwgTVgaLXbDUNqpWDQuKd1sh
```

这个在你同步的时候无法正常同步链上数据时候特别有用, 这时可以试下在启动 daemon 的时候禁用自动连接 peers ，然后手动连接到一个正常节点，例如：

```bash
epik daemon --bootstrap=false
epik net connect {PEER_ADDR}
```

{PEER_ADDR} 可以是任意一个能够正常同步数据的节点地址。


#### 4 创建钱包

epik钱包创建支持两种类型钱包地址，bls和secp256k1。矿工地址必须为bls地址。

```bash
./epik wallet new bls
```

##### 4.1 查看余额

```bash
epik wallet balance [address]
```

##### 4.2 设置默认钱包

```bash
epik wallet set-default [address]
```

##### 4.3 交易转账

```bash
epik send [address] [amount]
```

#### 5 申请矿工

矿工创建需要向网络质押一定的EPK来参与挖矿，申请创建矿工节点时，先由已有余额的地址发起创建矿工交易，在交易上链并创建矿工成功后，再向矿工转账一笔质押金额来参与挖矿，每1GiB存储空间需要质押100EPK。

##### 5.1 创建矿工

创建矿工需要向网络发送创建矿工交易，用户可以向钱包申请。第三方矿工也可发送交易创建矿工。创建矿工交易代码如下：

```go
//构建创建矿工交易
spt, err := ffiwrapper.SealProofTypeFromSectorSize(abi.SectorSize(ssize))
params, err := actors.SerializeParams(&power.CreateMinerParams{
		Owner:         owner,
		Worker:        owner,
		SealProofType: spt,
		Peer:          abi.PeerID(h.defaultMinerPeer),
	})
createStorageMinerMsg := &types.Message{
		To:    builtin.StoragePowerActorAddr,
		From:  fromAddr,//用户地址，需要有一定余额
		Value: big.Zero(),

		Method: builtin.MethodsPower.CreateMiner,
		Params: params,

		GasLimit: 10000000,
		GasPrice: types.NewInt(0),
	}
//发送交易
signed, err := h.api.MpoolPushMessage(r.Context(), createStorageMinerMsg)
mw, err := h.api.StateWaitMsg(r.Context(), signed.Cid(), build.MessageConfidence)
var ma power.CreateMinerReturn
ma.UnmarshalCBOR(bytes.NewReader(mw.Receipt.Return))
actor=ma.IDAddress//miner-actor
```

##### 5.2 质押转账

向新创建的矿工actor转账一笔质押金额，保证矿工能参与挖矿。

```bash
epik send [miner-actor] [amount]
```

##### 5.3 初始化存储矿工

在CLI窗口中，运行以下命令来启动矿工：

```bash
epik-storage-miner init --actor=ACTOR_VALUE_RECEIVED --owner=OWNER_VALUE_RECEIVED
ACTOR_VALUE_RECEIVED替换为矿工ID，OWNER_VALUE_RECEIVED替换为BLS地址，类似于这样：
epik-storage-miner init --actor=t01424 --owner=t3spmep2xxsl33o4gxk7yjxcobyohzgj3vejzerug25iinbznpzob6a6kexcbeix73th6vjtzfq7boakfdtd6a
```

#### 6 开始挖矿

运行这个命令开始挖矿（可以使用上述提到过的screen命令来在后台运行）：

```bash
epik-storage-miner run
```

注意：因为需要下载证明参数，所以可能需要一定时间。
想要获取当前挖矿信息，可以运行以下命令：

```bash
epik-storage-miner info
```



