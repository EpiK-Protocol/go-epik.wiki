### 1. Explanation about `epik-miner info`
```
## Example

Chain: [sync ok] [basefee 100 aEPK]
Miner: f09999 (8 MiB sectors)
Power: 1.43 Gi / 269.1 Gi (1.3383%)
	Raw: 802.2 MiB / 173.52 GiB (0.6652%)
	Committed: 896 MiB
	Proving: 896 MiB
Expected block win rate: 236.0592/day (every 6m6s)

Deals: 357, 904.2 MiB
	Active: 347, 824.2 MiB

Miner Balance:        70860.342 EPK
      Vesting:        27319.964 EPK
      Available:      42540.378 EPK
      Mining Pledge:  1000 EPK
Worker Balance:   4968980.087 EPK
Total Spendable:  5011520.464 EPK

Sectors:
	Total: 92
	Proving: 91
	Removed: 1
```

* `Power(this miner/network)` 
Effective power from active deals.
* `Raw(this miner/network)`
Raw power from active deals, almost the same as total size of files.
* `Committed(this miner)`
Total size of sectors committed, 8 MiB per sector.
* `Proving(this miner)`
Total size of effective sectors, 8 MiB per sector.
* `Expected block win rate(this miner)`
Expected number of blocks daily mined.
* `Deals(this miner)`
Total number of deals submitted.
* `Active(this miner)`
 Total number of effective deals.
* `Miner Balance(this miner)`
Miner balance, including vesting/vested mining rewards and mining pledge.
* `Vesting(this miner)`
Locked mining rewards.
* `Available(this miner)`
Withdrawable miner funds, including vested rewards.
* `Mining Pledge(this miner)`
Pledge for mining.
* `Worker Balance(this miner)`
Worker balance.
* `Total Spendable(this miner)`
Total withdrawable funds, including `Available` and `Worker Balance`.
* `Sectors: Total(this miner)`
Total number of sectors submitted.
* `Sectors: Proving(this miner)`
Number of effective sectors.
* `Sectors: Removed(this miner)`
Number of sectors removed, the possible reasons are: the sector isn't activated before proposal expiration, no window PoSt submitted for a too long time and terminated by the miner, etc.

### 2. How to retrieve manifesto
Manifesto is the first file stored on EpiK network. It is uploaded by genesis expert, that is **f01000**.

List all files of genesis expert, the info returned includes `PieceCid`, `RootCid` and `Size` of each file.
```bash
epik expert file list f01000
```
Retrieve manifesto file.
>Replace `{manifestoPieceCid}` and `{manifestoRootCid}` with the mainnet value.
```bash
epik client retrieve --miner=f01001 --pieceCid={manifestoPieceCid} {manifestoRootCid} ./manifesto
```