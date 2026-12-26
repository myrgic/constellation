# The protocol

How a node keeps its ledger, signs its state and judges its peers, and where this sits in CogOS. For a short introduction and how to run it, see the [README](../README.md).

## Node structure

```
Node
├── Identity     ECDSA P-256 keypair, NodeID = SHA-256(pubkey DER)
├── GitStore     go-git in-process repo, events as events/{seq:08d}.json
├── PeerRegistry Known peers, EMA trust scores, identity conflict detection
├── Heartbeat    5s ticker: append event, commit, sign state, broadcast
└── HTTP Server  6 endpoints for inter-node communication
```

## Heartbeat protocol

Every 5 seconds, each node:

1. Generates an event and appends it to the ledger
2. Commits the event to git as `events/{seq:08d}.json`
3. Computes the tree hash of the `events/` directory
4. Signs `{node_id, listen_addr, tree_hash, seq, last_hash, timestamp}` with its ECDSA key
5. POSTs the signed heartbeat to all known peers

On receipt, the peer:

1. Verifies the ECDSA signature
2. Verifies that the NodeID matches the public key (prevents relay attacks)
3. Checks sequence consistency (`seq == last_known + 1`)
4. Updates the EMA trust score: `trust = 0.8 * trust + 0.2 * (consistent ? 1.0 : 0.0)`
5. Checks for identity conflicts (same NodeID from different address within 30s)

## Trust scoring

Trust is tracked per peer, per node, as an EMA over heartbeat consistency.

| Level | Score | Meaning |
|-------|-------|---------|
| Trusted | >= 0.7 | Consistent heartbeat history, peer is reliable |
| Pending | >= 0.4 | Insufficient history to judge |
| Suspect | >= 0.2 | Recent inconsistencies detected |
| Rejected | < 0.2 | Persistent drift or identity conflict |

After 2 consecutive drifts, the verifier issues a **challenge**: it requests an event range from the suspect peer and re-validates the hash chain locally.

## HTTP endpoints

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/heartbeat` | Receive signed state snapshot from peer |
| GET | `/peers` | List all peers with trust scores |
| POST | `/challenge` | Request event range for re-validation |
| POST | `/join` | New node announces itself, receives peer list |
| GET | `/health` | Self-coherence check (3-layer validation) |
| GET | `/state` | Full state dump (node state + peer summaries) |

## Repo layout

```
.
├── go.mod                      # Standalone module, dep: go-git/v5
├── go.sum
├── ledger.go                   # RFC 8785 canonical JSON, SHA-256 hash chain
├── identity.go                 # ECDSA P-256 keygen, NodeID, sign/verify
├── gitstore.go                 # go-git in-process repo, event storage
├── coherence.go                # 3-layer validation (chain, schema, temporal)
├── node.go                     # Node lifecycle, state management
├── protocol.go                 # HTTP handlers (6 endpoints)
├── heartbeat.go                # Background ticker, ECDSA-signed broadcast
├── constellation.go            # EMA trust scoring, identity conflict detection
├── cmd/constellation/          # CLI: node, status, tamper
├── Dockerfile                  # Multi-stage: golang:1.24-alpine → alpine:3.21
├── docker-compose.yml          # 3-node constellation (alpha, beta, gamma)
├── docker-compose.test.yml     # Test overlays (delta join, attacker theft)
└── test/
    ├── scenario_happy.sh       # Trust convergence
    ├── scenario_drift.sh       # Tamper detection
    ├── scenario_theft.sh       # Stolen-key rejection
    ├── scenario_join.sh        # Dynamic join
    └── run_scenarios.sh        # Run all, report PASS/FAIL
```

## The Constellation substrate

Constellation is one architecture applied to multiple node populations.

The same primitives (RFC 8785 canonical JSON, SHA-256 content hashing, a git-backed `events/{seq:08d}.json` chain with `prior_hash` linking, a tree-hash state fingerprint, and EMA-weighted decay signals over relationships) compose into a substrate that hosts:

| Population | What the node represents | Where it lives |
|---|---|---|
| Peer nodes | Physical machines participating in the trust mesh | This repo |
| Identities | Principals (users, agent personas), OIDC-shaped (iss/sub/aud + claims) | cogos kernel, as a CRD |
| Cogdocs | Memory atoms with frontmatter and refs | cogos kernel, in the workspace overlay |
| Channels | Persistent conversation rooms | cogos kernel, as a CRD |
| Sessions | Live agent or human attachments | cogos kernel, as bus events |
| Agents | Reconciled agent specs | cogos kernel, as a CRD |

Each population gets hash-chained history, EMA-weighted relationship signals, and O(1) verification by being in the constellation. Adding a new population is a schema extension, not a structural rebuild.

This repo specifies and implements the peer-node projection. Other projections live in the [cogos kernel](https://github.com/myrgic/cogos), where the generic plan/apply reconciliation loop in `pkg/reconcile` interprets each population's spec.

## Three-layer model

| Layer | What | Where |
|---|---|---|
| **L1 — Node** | Physical peer machine. ECDSA P-256 keypair, NodeID = SHA-256(pubkey DER), signed heartbeats, git-backed ledger. | This repo. |
| **L2 — Identity** | Principal (user or agent persona). OIDC-shaped: iss, sub, aud, claims. Global identity, per-audience expressions. | cogos kernel: `kind: Identity` CRD reconciled by `pkg/reconcile`. L1 node keys are specified to sign L2 attestations, but that wiring is not live: `ConstellationBridge` is currently a no-op (`NilBridge`) pending a stable public API (see cogos ADR-099). |
| **L3 — Presence** | Ephemeral activation of an L2 identity. Spatial shape (current attention distribution) plus temporal pattern (recent action sequence). | Not stored. Query-derived from the kernel's attention table and bus event log. |

L1 is necessary because peer-to-peer trust needs a stable signing key bound to a verifiable history. L2 is necessary because principals are not the same as machines (one user spans many machines; one machine hosts many agents). L3 is emergent because freezing it as state creates stale-presence bugs and blurs the line between pattern and instance.

## Cross-workspace composition

The CogOS workspace model is hierarchical and recursive: a workspace can have an upstream the way a git repo has a remote, and that upstream can have its own upstream, with selective promotion of knowledge between layers. A workspace is just a directory with a `.cog/` overlay, and the overlay is composable across the hierarchy.

That hierarchy needs trust to be safe. Constellation is the mechanism: peer nodes verify each other through hash-chained ledgers and EMA-weighted reputation, and trust scores gate which peers can attest to which knowledge. The substrate is what makes "compose workspaces like git remotes, but recursive" actually work without an authority granting permissions from above.

Status: BEP-based workspace sync currently gates peers by static configuration (per-peer `Trusted` flag). Constellation EMA-weighted gating of sync envelopes is specified against the `ConstellationBridge` seam in the cogos kernel, but not yet wired: the seam has one implementation today, a no-op `NilBridge` stub, and the import is blocked on constellation's public API stabilizing (cogos ADR-099).
