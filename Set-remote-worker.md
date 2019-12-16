###  set lotus daemon and lotus-storage-miner
```sh
git clone https://github.com/filecoin-project/lotus.git
make clean all
sudo make install
lotus daemon
lotus-storage-miner init --actor=xxxx --owner=xxxx --sector-size=xxx
```

set multiaddr in ~/.lotusstorage/config.toml, example as below（set listen address and port）:
```sh
# Default config:
[API]
  ListenAddress = "/ip4/0.0.0.0/tcp/55555/http"
  Timeout = "30s"
#
[Libp2p]
  ListenAddresses = ["/ip4/0.0.0.0/tcp/0", "/ip6/::/tcp/0"]
#
#[SectorBuilder]
#  Path = ""
#  WorkerCount = 5
#  DisableLocalPreCommit = false
#  DisableLocalCommit = false
#

```

```sh
lotus-storage-miner run
```
### set lotus-seal-worker
```sh
ssh user@remote 'mkdir .lotusstorage'
scp ~/.lotusstorage/api ~/.lotusstorage/token user@remote:.lotusstorage
scp lotus-seal-worker user@remote:
scp /var/tmp/filecoin-proof-parameters/v20* user@remote:/var/tmp/filecoin-proof-parameters ssh user@remote
./lotus-seal-worker run
```

