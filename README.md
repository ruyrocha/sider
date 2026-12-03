# sider

`redis` spelled backwards :)

## What?

`sider` is a Redis-compatible server in Go, using only the standard library and
shipped as one binary. It speaks RESP2 and RESP3 and supports strings, hashes,
lists, sets, sorted sets, streams, pub/sub, AOF and RDB persistence, and
primary/replica replication.

## Why?

A cache cluster is usually treated as a black box until a failover loses data.
`sider` is a small, readable implementation of the whole thing, built so that
every failure can be replayed and explained.

## Hardcore feature

Redis Cluster, written from scratch:

- 16384 hash slots and the gossip bus between nodes
- Failure detection and replica failover elections
- Live slot migration while writes keep arriving, with the MIGRATING and
  IMPORTING states and ASK and MOVED redirects

It all runs in a deterministic simulator on a virtual clock, so a network
partition in the middle of a migration can be replayed step by step.

## Verifiable

- Redis's own Tcl test suite, run in external-server mode
  (`./runtest --host --port`), passes for every command `sider` implements.
- Real Redis replicas can replicate from a `sider` primary, and `sider` loads
  RDB files written by Redis.
- `redis-cli --cluster check` reports OK, and `redis-cli --cluster reshard`
  moves slots while `redis-benchmark` keeps writing, with zero errors.
- A history checker over simulated runs confirms that no acknowledged write is
  lost during a slot migration without failures, and that every write lost under
  failover falls inside the loss window Redis documents.

## Scope

About 5 weeks: protocol and data types; persistence and replication; cluster bus
and failover; slot migration; simulator and checker.
