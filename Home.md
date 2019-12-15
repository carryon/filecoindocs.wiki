## Set remote worker:
* `lotus daemon`
* `lotus-storage-miner init --actor=xxxx --owner=xxxx --sector-size=xxx`
* set multiaddr in ~/.lotusstorage/config.toml （set listen address and port）
- exsaple:
~```
```
* `lotus-storage-miner run`
* `make lotus-seal-worker`
* `ssh user@remote 'mkdir .lotusstorage'`
* `scp ~/.lotusstorage/api ~/.lotusstorage/token user@remote:.lotusstorage`
* `scp lotus-seal-worker user@remote:`
* `scp /var/tmp/filecoin-proof-parameters/v20* user@remote:/var/tmp/filecoin-proof-parameters ssh user@remote`
* `./lotus-seal-worker run`
