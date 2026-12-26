# Constellation

[![Go Report Card](https://goreportcard.com/badge/github.com/myrgic/constellation)](https://goreportcard.com/report/github.com/myrgic/constellation)

**Machines that trust each other for how they've behaved, not only for the key they hold.**

Each node keeps a hash-chained log of events in a git repository. Every five seconds it
signs a short summary of that log and sends it to its peers. A peer checks the signature
and that the summary carries the next number in the sequence, and its trust in the node
rises or falls with the answer. There is no certificate authority, no shared secret and no vote.

So a copied key isn't enough. Whoever holds it can sign, but starts without the history
the peers remember, and answers from a second address, and both show.

This is a reference implementation in Go, version 0.2. It is meant as the trust layer
between [CogOS](https://github.com/myrgic/cogos) machines, but the kernel doesn't use it
yet: it has the place to plug it in, with nothing behind it.

## Try it

You need Go 1.24 or newer. This starts three nodes on one machine:

```bash
git clone https://github.com/myrgic/constellation.git
cd constellation
go build -o constellation ./cmd/constellation

./constellation node --name alpha --port 8101 --hostname localhost \
    --data-dir /tmp/constellation/alpha --peers localhost:8102,localhost:8103 &
./constellation node --name beta --port 8102 --hostname localhost \
    --data-dir /tmp/constellation/beta --peers localhost:8101,localhost:8103 &
./constellation node --name gamma --port 8103 --hostname localhost \
    --data-dir /tmp/constellation/gamma --peers localhost:8101,localhost:8102 &
```

After about 30 seconds, ask one of them what it thinks of the others:

```bash
curl -s http://localhost:8101/peers      # trust rises towards 1; from 0.7 a peer is "trusted"
curl -s http://localhost:8101/health     # does this node's own log still hold together?
```

`kill %1 %2 %3` stops them. `docker compose up -d --build` starts the same three in
containers.

## What it shows

Four scenarios run against real nodes, with Docker, `jq` and `curl`:

| Script | What happens |
|---|---|
| `test/scenario_happy.sh` | Three nodes start as strangers and come to trust each other. |
| `test/scenario_drift.sh` | An event on one node's disk is altered. The node's own health check fails. |
| `test/scenario_theft.sh` | One node's key is copied to another machine. The peers notice and reject the copy. |
| `test/scenario_join.sh` | A fourth node joins through one peer, finds the rest and earns trust. |

`bash test/run_scenarios.sh` runs all four, and `go test ./...` the unit tests.

The theft scenario copies the key alone. The peers can't tell which of the two is real, so
they reject the original node along with the copy. The scenario says nothing about an
attacker who also copies the log and takes the original node offline.

## Read further

- [The protocol](docs/PROTOCOL.md): heartbeats, the trust score, HTTP endpoints, the
  layout of the code, and how the idea extends beyond machines.
- [The paper](docs/PAPER.md): the longer argument.
- [CHANGELOG.md](CHANGELOG.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
