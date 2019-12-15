## Set remote worker:
```sh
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
make lotus-seal-worker
ssh user@remote 'mkdir .lotusstorage'
scp ~/.lotusstorage/api ~/.lotusstorage/token user@remote:.lotusstorage
scp lotus-seal-worker user@remote:
scp /var/tmp/filecoin-proof-parameters/v20* user@remote:/var/tmp/filecoin-proof-parameters ssh user@remote
./lotus-seal-worker run
```

