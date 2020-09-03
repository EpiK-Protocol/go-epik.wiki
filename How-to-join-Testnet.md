#### 1. System Requirements

EpiK Protocol supports Linux and MacOS now. At least 8GB RAM is required. This article will describe how to join EpiK Protocol Test step by step on Ubuntu 18.04.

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

#### 2 Installation

##### 2.1 Download

```bash
git clone https://github.com/EpiK-Protocol/go-epik.git
cd go-epik/
```

##### 2.2 Compile & Install

```bash
make all 
sudo make install
```

#### 3 Launch Node

Launch epik daemon firstly via screen.

```bash
apt install screen 
screen -S epik
epik daemon
```

> EpiK Testnet bootstrap nodes:
> /ip4/171.221.243.41/tcp/38407/p2p/12D3KooWCGE4PLE2NiGXWGMacVtWcRcj1UVrXiRnx658ZXEyPhwL

manual connect command:
> epik net connect [node]

#### 4 Create Wallet

EpiK Protocol supports bls and secp256k1 wallet. Miner's wallet should be type of bls.

```bash
./epik wallet new bls
```

##### 4.1 Check Balance

```bash
epik wallet balance [address]
```

##### 4.2 Default Wallet

```bash
epik wallet set-default [address]
```

##### 4.3 Transfer

```bash
epik send [address] [amount]
```

#### 5 Register Miner

User should deposit tEPK (100 EPK per GB) to register a new miner. 

##### 5.1 Faucet

Download EpiK Portal to fill the application form. You will receive 201 tEPK after application passed. 

##### 5.2 Register

200 tEPK is enough to init a epik node with 2GB storage space. Configuration of 512MB sector size and 4 sectors is recommended in EpiK Protocol Testnet. Miner need to send a message to EpiK Protocol Testnet to register a new miner via the following codes:

```go
// build transaction
spt, err := ffiwrapper.SealProofTypeFromSectorSize(abi.SectorSize(ssize))
params, err := actors.SerializeParams(&power.CreateMinerParams{
		Owner:         owner,
		Worker:        owner,
		SealProofType: spt,
		Peer:          abi.PeerID(h.defaultMinerPeer),
	})
createStorageMinerMsg := &types.Message{
		To:    builtin.StoragePowerActorAddr,
		From:  fromAddr, // at least 1 tEPK balance
		Value: big.Zero(),

		Method: builtin.MethodsPower.CreateMiner,
		Params: params,

		GasLimit: 10000000,
		GasPrice: types.NewInt(0),
	}
// send transaction
signed, err := h.api.MpoolPushMessage(r.Context(), createStorageMinerMsg)
mw, err := h.api.StateWaitMsg(r.Context(), signed.Cid(), build.MessageConfidence)
var ma power.CreateMinerReturn
ma.UnmarshalCBOR(bytes.NewReader(mw.Receipt.Return))
actor=ma.IDAddress//miner-actor
```

##### 5.3 Deposit

200 tEPK should be deposited into the miner wallet to activate 2GB storage space. 

```bash
epik send [miner-actor] [amount]
```

##### 5.4 Init Miner

```bash
epik-storage-miner init --actor=ACTOR_VALUE_RECEIVED --owner=OWNER_VALUE_RECEIVED, such as:
epik-storage-miner init --actor=t01424 --owner=t3spmep2xxsl33o4gxk7yjxcobyohzgj3vejzerug25iinbznpzob6a6kexcbeix73th6vjtzfq7boakfdtd6a
```

#### 6 Start Mining

```bash
epik-storage-miner run
```