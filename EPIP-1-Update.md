# EPIP 1 Update

## Update

### Features

-  Support pledge transfer, pledge address can transfer the base pledge to other miners

### Bugs fix

- Fixed an issue where data could not be reencapsulated after SEAL failed;
- Fixed domain expert voting issues；

*Notice: This upgrade is mandatory for all miners. Otherwise, miners can't produce blocks to generate revenue.*

## Upgrade

Update the latest version of the code and restart the node after compilation.

- rebuild node

```
cd go-epik
git checkout master
git pull
make all
make install
```
- restart daemon and miner.