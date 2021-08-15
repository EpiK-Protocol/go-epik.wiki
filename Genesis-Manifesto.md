Manifesto is the first file stored on EpiK network. It is uploaded by genesis expert, that is **f01000**.

List all files of genesis expert, the info returned includes `PieceCid`, `RootCid` and `Size` of each file.
```bash
epik expert file list f01000
```
Retrieve manifesto file. This may take a long time to finish.
```bash
epik client retrieve --miner=f01001 --pieceCid=baga6ea4seaqliyi32iihlk2mzbjpmt3nrotnwr2ikhhdv6exfy5ajbrjde4jgeq bafk2bzacebhc2jddzjp2dbmncfkzp65hcghctexr434klqmfptyko2ri5vscm ./manifesto
```