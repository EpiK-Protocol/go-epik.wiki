# Background

[EPIP-1](https://epikprotocol.medium.com/epip-1-is-coming-b79f194fea9f) has been passed in [EpiK PreDAO](https://www.epik-protocol.io/predao) with 37.68% of EPKers involved and 71.92% of them supported. The result is described [here](https://epikprotocol.medium.com/a-good-beginning-of-epik-predao-ed02520ff792).

EPIP-1 aims to change the lock-up period of the basic pledge from 0 days to 60 days. 

If you want to activate a knowledge node, you need to pledge 1000 EPK as the basic collateral. Before EPIP-1 taking effect, you could withdraw the basic collateral immediately. After EPIP-1 taking effect, you have to wait 60 days after applying for withdrawal before getting back the 1000 EPK.

In order to avoid unrecoverable failures of the nodes, the efficiency of the use of funds is reduced, we have upgraded go-epik to support the transfer pledge function. The latest version will be committed to [go-epik/master](https://github.com/EpiK-Protocol/go-epik/tree/master) branch tagged with _EPIP-1 Update_ at **Sep 23 15:25:00 UTC 2021**.

# EPIP-1 Update

## Features

- Support pledge transfer, pledge address can transfer the base pledge to other miners
- Fixed an issue where data could not be re-sealed after SEAL failed;
- Optimize the calculation of domain expert voting rewards;

## How to Transfer Pledge

Because miner's base pledge has a withdrawal time, users need to submit a withdrawal request first. Miner's base pledge can apply withdraw or transfer to other miners.

### Apply for withdraw
The current miner's redemption cycle is `T+60`, and the user needs to submit withdrawal request first and can withdraw the token only after the redemption time reaches.

```
epik client mining-pledge applyfor-withdraw <minerId>
```

### Withdraw pledge
Withdraw the pledged token after the time is reached.

```
epik client mining-pledge withdraw <minerId>
```

### Transfer pledge
Users can transfer miner's base pledge token to other miners.

```
epik client mining-pledge transfer <srcMinerId> <destMinerId>
```

## How to Upgrade 

Update the latest version of the code and restart the node after compilation.

#### Step 1 - download the latest codes

```
cd go-epik
git checkout master
git pull
```
#### Step 2 - check the commit hash

```
git log
```

check the latest commit hash is XXX (the hash will be updated in this tutorial at **Sep 23 15:25:00 UTC 2021**)


#### Step 3 - rebuild the codes

```
make all
make install
```

#### Step 2 - restart daemon and miner.

```
epik daemon
epik-miner run

```


# Notice

This upgrade is mandatory for all knowledge nodes. Otherwise, old knowledge nodes can't produce blocks to get rewards.
