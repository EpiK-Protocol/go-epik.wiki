第一步，恢复epik运行，确认epik同步状态
```
epik sync status
epik sync wait
```
第二步，重新导入钱包
```
cat '你的私钥' >>./keyfile
epik wallet import ./keyfile
```
第三步，重新初始化矿工，把t0xxxx替换成之前矿机的minerID
```
epik-storage-miner init --actor t0xxxxx --nosync
```
第四步，启动挖矿
```
nohup epik-storage-miner run --nosync &
```
查看矿工状态
```
epik-storage-miner info
```