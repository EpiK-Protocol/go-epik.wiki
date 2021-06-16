1. Each airdrop cycle is 2880 block height. Whenever the testnet height increases by a multiple of 2880,  the airdrop reward will be calculated; 
2. The number of airdrops is the number of blocks produced by Miner in present * (10000 / the number of blocks produced by the entire network in present); 
3. Effective airdrop target: 
* 3.1. The reward will be directly included in Miner's CoinBase address; 
* 3.2. Miner's CoinBase address is Miner's owner address in default; 
* 3.3. You can use the epik-miner actor set-coinbase --really-do-it xxxx command to re-specify the CoinBase address; 
* 3.4. CoinBase can directly use the wallet address; 
* 3.5. CoinBase address wallet needs to be manually reviewed by Miner; 
* 3.6. The same CoinBase can receive the reward of multiple Miners, and there is no longer a restriction on multiple Miners to specify a CoinBase;