# ens

A [nuthatch](https://github.com/nuthatch-org/nuthatch) nest: **ENS Registry on Ethereum**.

The ownership graph: owners, resolvers and TTLs.

One binary, one config file, no graph-node, no gateway, no query fees.

## What it indexes

**Chain:** `mainnet`. **1 contract**, **5 tables**.

| alias | address |
|---|---|
| `c0` | `0x00000000000c2e074ec69a0dfb2997ba6c7d2e1e` |

## Verified

Indexed blocks **25,791,620 to 25,811,556** and sealed **4,635 events**. Every table below is generated from the vendored ABIs, and the run above is what this nest actually decoded, not an estimate.

## Read this before trusting it

- Registry only. Resolvers and text records are a separate surface and are **not** covered.

## Run it

Measured with the `nuthatch` v5.25.5 release binary, from an empty directory, on an Alchemy mainnet endpoint:
clone in under 1 s, backfill of the last 50,000 blocks in 7 s (54,493 events), caught up to the tip
8 s after the command started (timestamps trimmed from the log lines below).

```console
$ nuthatch init --from https://github.com/nuthatch-org/ens
✓ nest 'ens' ready - ens on mainnet, 1 contract(s), 5 table(s), 0 anonymous event(s) skipped
$ cd ens
$ nuthatch dev --dir . --backfill 50000 --seal-direct --rpc "$NUTHATCH_RPC"
INFO indexing nest 'ens' on mainnet: 1 contract(s), 5 table(s), 0 anonymous skipped, finality Depth(64), window 20
INFO seal-direct backfill: 26556069..=26606005 (tip 26606069, 1-way)…
INFO ✓ sealing history done - 54493 events over blocks 26556069..=26606005 in 7s, 8318 ev/s
INFO ✓ caught up to tip at block 26606070 - 6 events in 0s, 21 ev/s; now following
```

In a second terminal:

```console
$ nuthatch sql --dir . 'SELECT count(*) AS new_owner_events FROM "c0__new_owner"'
 new_owner_events
------------------
 27740
$ nuthatch sql --dir . 'SELECT resolver, count(*) AS n FROM "c0__new_resolver" GROUP BY resolver ORDER BY n DESC LIMIT 3'
 resolver                                   | n
--------------------------------------------+------
 0x0000000000000000000000000000000000000000 | 23478
 0xa4a2d86b30896fe5c4f2a7f2ee0bde3dbff26924 | 1266
 0xf29100983e058b709f3d539b0c765937b804ac15 | 83
```

(Counts are from a run on 2026-12-11 and move with the chain. The zero address is a resolver being cleared.)

**Bring your own RPC.** `$NUTHATCH_RPC` is any Ethereum mainnet endpoint, for example a free Alchemy,
Infura or dRPC key; check it first with `nuthatch doctor --rpc "$NUTHATCH_RPC"`. The keyless endpoint in
`nuthatch.toml` (`https://eth.drpc.org`) is enough to follow the tip, but it is rate-limited and a 50,000-block
backfill from it was answered with HTTP 429 on 2026-12-09 (measured on the aave-v3 nest, same endpoint).
Keep keys out of `nuthatch.toml`: it is pinned into the nest's content address and must never carry a
credential, which is why the key goes on the command line.

If port 8288 is taken, add `--listen 127.0.0.1:<port>` to `dev` and `--url http://127.0.0.1:<port>` to `sql`.
`dev` writes `.admin-token` into the nest directory; it is listed in `.gitignore`.

## Tables

```
c0__approval_for_all
c0__new_owner
c0__new_resolver
c0__new_t_t_l
c0__transfer
```
