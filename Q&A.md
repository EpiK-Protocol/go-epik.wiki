### 1. 关于`epik-miner info`显示信息的解释
```
## 示例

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

* `Power` 
链上有效文件的生效算力
* `Raw`
链上有效文件的原值算力，约等于文件的实际大小
* `Committed`
链上已提交扇区的总空间大小
* `Proving`
链上有效扇区的总空间大小
* `Expected block win rate`
预计每天能产出多少个区块
* `Deals`
总共提交的deal数量
* `Active`
已封装到扇区且生效算力的deal数量
* `Miner Balance`
Miner拥有的总资产，包括锁定的、未锁定的、抵押
* `Vesting`
处于锁定期的矿工奖励
* `Available`
矿工可提出的资产，包括锁定到期的矿工奖励
* `Mining Pledge`
矿工抵押金额
* `Worker Balance`
worker账户余额
* `Total Spendable`
矿工所有可用余额，包括`Available`和`Worker Balance`
* `Sectors: Total`
提交的扇区总数
* `Sectors: Proving`
有效扇区总数
* `Sectors: Removed`
移除的扇区总数，移除的原因包括：过期未完成上链、长时间未提交POST证明导致失效、人为终止等