Manifesto is the first file stored on EpiK network. It is uploaded by genesis expert, that is **f01000**.

List all files of genesis expert, the info returned includes `PieceCid`, `RootCid` and `Size` of each file.
```bash
epik expert file list f01000
```
Retrieve manifesto file. This may take a long time to finish.
>Replace `{manifestoPieceCid}` and `{manifestoRootCid}` with the mainnet value.
```bash
epik client retrieve --miner=f01001 --pieceCid={manifestoPieceCid} {manifestoRootCid} ./manifesto
```