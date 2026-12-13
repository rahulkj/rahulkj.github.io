---
title: "What problem does Firn solve? One broker for streams and queues"
date: 2026-12-13T10:00:00-05:00
description: "Firn tackles the split between streaming and queue infrastructure — and the security, DLQ, and disaster-recovery glue that usually comes with it"
featured: true
draft: false
toc: true
categories:
  - Technology
tags:
  - golang
  - messaging
  - streaming
  - distributed-systems
  - event-broker
---

Every team I know that grows past a handful of services ends up running *two* messaging systems. A log for events — Kafka, Kinesis, Pub/Sub. And a queue for work — RabbitMQ, SQS, Redis. Each one is good at its job. Together they're an operational tax: two systems to secure, two sets of semantics to learn, connectors gluing one to the other, and application code compensating for the differences.

[Firn](https://github.com/rahulkj/firn) is my attempt to collapse that split. It's a from-scratch event broker in Go that gives you streaming and queue semantics over one shared append-only log. This post is about the specific problems that design is meant to solve — and just as importantly, the ones it doesn't.

---

## Problem 1: Stream and queue are the same log in two disguises

Think about what each system actually does. A stream topic is an ordered, retained, replayable log. A queue is also an ordered list of records, except delivery is tracked per message: claim it, ack it, redeliver if nobody did. The underlying primitive in both cases is an append-only log. The industry just productized them separately.

So Firn stores records once, in one segmented file log, and lets you consume that log two ways:

| Mode | Semantics | Typical use |
|------|-----------|-------------|
| **Stream** | Topics, partitions, offsets, consumer groups | Event streams, replay, fan-out |
| **Queue** | Pull, visibility lease, ack, redelivery, DLQ | Task dispatch, job processing |

Produce once, and the same record can be replayed by a stream consumer *and* pulled by a queue consumer. No connector, no "sync the topic into the queue" pipeline, no second broker to reason about during an incident.

---

## Problem 2: DLQs and redelivery are always hand-rolled

In Kafka-land, poison-pill handling is your problem: consume, fail, retry logic, a side topic for the dead letter, a consumer for the side topic. In queue-land you get a DLQ, but replaying an event history means reaching for a different tool.

In Firn, queue mode has this built in. A consumer pulls messages with a visibility lease. If it doesn't ack in time, the message is redelivered. After 3 attempts it's diverted to `<queue>.dlq`, an auto-created stream topic you can inspect and replay with the same fetch path as any other topic.

```sh
# create a queue topic
curl -X POST localhost:9460/topics -d '{"name":"jobs","partitions":1,"mode":"queue"}'

# pull up to 10 messages (30s default visibility lease)
curl -X POST localhost:9460/queues/jobs/pull -d '{"max_messages":10,"visibility_timeout_ms":30000}'

# ack a delivery
curl -X POST localhost:9460/queues/jobs/ack -d '{"delivery_id":"<id from pull>"}'
```

The guarantee is at-least-once, per message, ordering best-effort. No exactly-once — I'd rather state that plainly than pretend. But the redelivery and dead-letter story doesn't live in your application code anymore.

---

## Problem 3: Security is something you assemble yourself

Deploy Kafka, RabbitMQ, or NATS and the secure-by-default part is mostly on you: configure TLS, wire SASL, define ACLs, sort out roles, and discover that audit logging is either a plugin or a paid tier. Meanwhile the broker happily serves traffic in the meantime. That's how internal test clusters end up briefly — or not briefly — open to the network.

Firn flips this. A fresh broker is **fail-closed**: it serves only `/healthz` until you mint the first API key using the one-time bootstrap token printed on stderr. From then on:

- Keys are SHA-256-hashed, stored in the replicated `__api_keys` topic
- Roles are `viewer` < `operator` < `admin`
- Per-key token-bucket rate limiting (default 100 ops/s), plus per-IP anonymous limits
- Admin mutations land in the append-only `__audit` topic — in every mode, including `-dev`
- Mesh traffic between cluster nodes runs over a dedicated mTLS listener
- Data directories are `0700`, files `0600`

`-dev` exists for local tinkering, but it's loud about being open. The point is that "I forgot to turn auth on" stops being a plausible outage report.

---

## Problem 4: Heavyweight infrastructure for small systems

Kafka wants a JVM and cluster tuning. Pulsar wants brokers plus BookKeeper plus metadata services. RabbitMQ wants Erlang. All excellent, all battle-tested — and all a lot of machinery when what you actually have is a control plane, a job dispatcher, an audit fan-out, or an edge service that needs durable messaging in one static binary.

Firn is a single Go binary, MIT licensed, roughly 12k lines. `go run ./cmd/firnd` gets you an HTTP admin port (`:9460`), a gRPC data plane (`:9461`), and a working broker. No ZooKeeper, no etcd — cluster mode embeds its own Raft quorum. For the internal, low-throughput, durability matters more than raw speed case, that footprint is the feature.

---

## Problem 5: Durability you can't reason about

A broker you can't trust after `kill -9` is a liability with a nice API. Firn's storage engine is deliberately boring: CRC-validated frames in segmented logs, torn-tail recovery tested by actually killing the process mid-write, and offsets below the retention horizon failing loudly with `FailedPrecondition` instead of silently returning wrong data.

Throughput-wise, it keeps that boring posture honest. Fsync-per-append measured around 350 msg/s on an M-series laptop — not a number you'd put on a slide. Group commit (the `-flush-window=2ms` default) batches appends into one fsync and measured ~192k msg/s durable produce on the same hardware. Both numbers are in the repo's benchmarks, along with the defects the benchmark pass found. Which brings me to…

---

## Problem 6: Disaster recovery that scrambles your offsets

Replicate Kafka between regions and you learn an annoying fact: the offsets don't survive the trip intact. MirrorMaker-style tooling translates them, which means your standby cluster's positions are approximations, and cutover becomes a judgment call.

Firn's federation (still preview) takes the opposite route for passive DR: records replicate **byte-identically, offsets preserved**, and the sink cluster stays fenced — read-only — until a human cuts over. There's a runbook in the repo for exactly that moment. Active-active federation exists too, but there records are re-originated per cluster with fresh local offsets, because that's the honest trade-off. Preview-quality and unproven at scale, but the semantics are stated plainly instead of papered over.

---

## What Firn does *not* solve

I'd rather put this in the same post than let you discover it:

- **Exactly-once and transactions** — Firn is at-least-once. If you need Kafka-style transactional guarantees, use Kafka.
- **Ecosystem** — no Kafka wire compatibility, no Connect, no Schema Registry. Kafka clients cannot talk to Firn.
- **Throughput at scale** — ~192k msg/s durable on a laptop is respectable, but it's ~5× below the million-msg/s class, and the consumer-offset commit path has a known quadratic defect the project documents openly.
- **Multi-tenancy, tiered storage, geo-scale replication** — absent or preview. Pulsar and the managed clouds win these categories outright.
- **Maturity** — v0.5.x, single maintainer, no production deployments outside the repo. Cluster mode is GA for its documented envelope: single-region, fixed membership, 3+ nodes for HA, a restart window for upgrades.

If your problem is "run the business on messaging at massive scale," buy or self-host the incumbents. Firn's repo has a [comparison doc](https://github.com/rahulkj/firn/blob/main/docs/comparison.md) that says exactly this, row by row.

---

## So, when does Firn fit?

- You want **one** system for both event streams and task queues, without syncing between them
- You want DLQ, redelivery, audit, and auth in the box instead of in five config files and a paid tier
- You're building an internal control plane, edge service, or learning project and want a broker small enough to read end-to-end
- You need durable, `kill -9`-survivable storage with the invariants written down in [ADRs](https://github.com/rahulkj/firn/blob/main/docs/adr/012-architecture.md), not tribal knowledge

That's the gap Firn was built for. Not a Kafka replacement — a smaller answer to a narrower question: *what if stream and queue were the same log, secure by default, in one binary?*

The [docs site](https://rahulkj.github.io/firn/) and the [repo](https://github.com/rahulkj/firn) have the full picture, including where it loses.

Enjoy!