---
title: "Introducing Coffer — an encrypted secrets store you can actually finish reading"
date: 2026-12-13T08:45:00-06:00
description: "Coffer is a small Go secrets store with envelope encryption, path-based grants, transit, leases, and an audit log — Vault-like in shape, deliberately smaller in scope"
featured: true
draft: false
toc: true
categories:
  - Technology
tags:
  - golang
  - security
  - secrets
  - cli
  - infrastructure
---

Secrets tend to accumulate in the worst possible places. A `.env` file in three repos. A token in shell history. A database password in a YAML key someone committed "temporarily" two years ago. None of these is a dramatic breach story — they're just entropy, and they make rotation, auditing, and "who can read this?" painfully hard to answer.

That gap is why I built [Coffer](https://github.com/rahulkj/coffer).

**Coffer** *(n.) — a small, strongly made box for holding valuables.* It's an encrypted secrets store: a Go server (`cofferd`) that keeps every secret encrypted at rest in a database, and a Go CLI (`keyring`) that authenticates against it and saves, reads, and deletes secrets **by path**.

```text
$ keyring set services/api/db/password        # value read from stdin, no echo
· version 1, key k1, updated 2026-10-04 18:50Z by admin

$ keyring get services/api/db/password --raw | psql --no-password
```

Vault-like in shape, deliberately smaller in scope. What it does — authenticate, encrypt, grant, lease, transit, audit — it aims to do completely.

---

## Quick start

No Postgres needed to try it. Coffer runs on SQLite in about ten seconds:

```sh
make build
export COFFER_MASTER_KEY="$(./bin/keyring keygen)"    # exactly 32 bytes
./bin/cofferd &

# bootstrap admin password is generated and printed once to the log
grep -i password server.log
```

Then, from another shell:

```sh
export COFFER_SERVER=http://127.0.0.1:8080
./bin/keyring login --user admin
./bin/keyring namespace create prod --use

printf 'hunter2-but-longer' | ./bin/keyring set db/password
./bin/keyring get db/password --raw
./bin/keyring ls --long
```

`make smoke` runs through all of that against the built binaries and exits non-zero if any assertion disagrees. For anything beyond a laptop, `cofferd` also supports Postgres (`COFFER_DB_DRIVER=postgres`, `DATABASE_URL`).

---

## Secrets by path, grants by prefix

Secrets live at hierarchical paths, like file paths — `/services/api/db/password`, `/team_a/deploy/token` — and access is granted on prefixes:

```sh
keyring users grant alice --grant /team_a:read,write
keyring users grant alice --grant /services/api:read   # read-only
```

A grant covers a prefix and everything under it, overlapping grants resolve to the most specific prefix, and a denial message names the deciding grant — so the fix is one line instead of a debugging session. Every non-admin also gets a private `/users/<name>` home that no other non-admin can see, list, or guess their way into.

A **namespace** — the first path segment, registered server-side as a tenant — adds a membership gate in front of grants: non-members are refused, `reader` members can't write, and a whole namespace can be disabled. `namespace use prod` makes relative paths like `db/password` land under `/prod/` locally, while absolute paths always mean exactly what they say.

Path rules are strict and reject rather than repair — no `//`, no trailing slash, no `.` or `..` segments, a narrow alphabet of letters, digits, `.` and `_`. That's deliberate: the string you type and the string the ACL checks are the same string. There's no "helpful" normalization for `/services//api` to slip past a grant on `/services/api`.

---

## How secrets are stored

The storage model is **envelope encryption**, with post-quantum wrapping by default:

```text
master key ──PQ-hybrid wraps──► per-secret DEK ──AES-256-GCM──► payload
```

Every secret gets its own random 32-byte data encryption key (DEK). The DEK is wrapped with one of the server's master keys, and the payload is encrypted with the DEK under AES-256-GCM. The wrap itself is hybrid: **ML-KEM-1024 (FIPS 203) + AES-256-GCM**, with the DEK sealed under `HKDF(sharedSecret ‖ masterKey)`. Opening a secret requires breaking ML-KEM-1024 *and* holding the master key — a stolen database is a file of random bytes, even to an adversary with a future quantum computer.

A few consequences worth knowing:

- **The master key is never stored.** It arrives by environment variable at process start — exactly 32 bytes, and an all-zero key is refused at boot so a placeholder can't silently encrypt with no entropy. Lose it and every secret is unreadable; there's no recovery path, because a recovery path would be a second place the key is kept.
- **Rotation is cheap.** Changing the master key re-wraps DEKs per row instead of re-encrypting payloads, and upgrades any legacy wraps to PQ form on the way (`cofferd rekey`, resumable, with `--dry-run`).
- **Paths are authenticated.** The path is used as additional authenticated data, so a ciphertext moved to a different path fails to open — nobody can swap `/public/key` under `/private/key` in the database and have a client decrypt it into the wrong slot.

Passwords are hashed with Argon2id, with NIST SP 800-63B guidance followed: no composition rules (they produce `Password1!`), but a whole-password blocklist, all-digit and monotonic-run refusal, and repeated-unit detection. Tokens are random, stored as SHA-256 hashes, and compared timing-equalized.

---

## Typed credentials, versions, and rotation

A type is a plaintext label — not a second encryption layer — that says what shape the sealed value has, so the server can validate a write and `ls`/`find` can report what a path holds without decrypting it. Database credentials, certificates, SSH keys, S3/AWS/GCP/Azure credentials, registry logins, LDAP, Redis, Kafka, OAuth, webhooks — required fields are checked *before* the value is encrypted, so a `database` secret with no password is refused at the door rather than discovered by a deploy.

```sh
keyring set /prod/db --type database \
  --url 'postgres://app@db:5432/app' --username app --password 'db-pass'

keyring get /prod/db --key password          # one field, no siblings
keyring ls /prod --type database             # only databases
keyring get /prod/db --versions 5            # last five values, newest first
```

Every write records the version it replaced, in the same transaction as the live row — deleting a path deletes its history too, because a version for a path that no longer exists is a ghost, not a backup. And `keyring rotate` replaces the value at an existing path while leaving the note, bundle shape, and (for certificates) subject, SANs, and validity standing — refusing paths that don't exist, because creating a credential by typo is how you end up with two secrets and using neither.

Certificates get first-class treatment: `keyring certgen` creates self-signed or CA-signed certs with SANs and stores them as bundles, the private key never leaves your machine, and a CA can live in Coffer itself so its key never leaves the server at all.

---

## Generating secrets nobody has to see

One of my favourite details: passwords can be minted **server-side**, so the value never crosses the network and is never returned unless you explicitly ask to see it.

```sh
# the token is created inside the server — nobody, including you, ever sees it
keyring passgen --store /tokens/api

# ...and read it back when you genuinely need to
keyring get /tokens/api --raw
```

Every copy of a credential is a copy that has to be rotated when it leaks. A token minted for a service shouldn't be readable by the person who minted it. `passgen` also works with no server, no session, and no network — which is exactly the situation you reach for it in — and `keyring keygen` mints master keys and transit key material locally.

---

## Tokens for automation, transit, and leases

For services and CI, `keyring` mints **named API tokens**: namespace-scoped, mode-scoped (read by default), shown once, stored as hashes, and unable to administer anything or mint further tokens.

```sh
keyring tokens create --name ci-deploy --namespace prod --mode read --ttl 720h
COFFER_TOKEN=<value> keyring get db/password --raw
```

Beyond basic get/set, Coffer covers the three features that usually force you up a tier:

- **Transit** — encrypt/sign-as-a-service with versioned keys that live server-side in a sealed table no secrets route can read. Your apps ask Coffer to transform data instead of holding keys. Rotation appends a version; old versions keep decrypting.
- **Leases** — any credential takes a TTL at write time and expires (`410`) after it; renew and revoke act without rewriting values. Expiries are enforced by a sweeper every 30 seconds.
- **Dynamic database credentials** — ephemeral Postgres roles minted per issuance under a lease. Expiry or revoke drops the role and deletes the secret. Off unless you configure an admin connection, which is treated like a master key.

```sh
keyring transit create /transit/prod/deploy-key --type aes
printf 'payload' | keyring transit encrypt /transit/prod/deploy-key

keyring set db/password --ttl 720h
keyring leases revoke <lease-id> --force
```

---

## Audit, export, and the awkward important bits

The audit log records **who did what, to which path — never the value**. Generating, rotating, reading a revealed value, token and namespace changes, even denied attempts are distinct, filterable audit verbs (`keyring audit --denied`, `--actor`, path and time filters applied server-side). Audit entries can optionally stream to a SIEM via webhook; the database log remains the system of record.

Export gets the same careful treatment, precisely because it's the highest-risk command in the CLI:

```sh
keyring export /team_a --format yaml --out team_a.yaml --force   # 0600, plaintext
keyring import --file backup.json --dry-run                      # what would change
keyring import --file backup.json --force                        # do it
```

It never runs implicitly, it confirms while naming how many secrets are about to leave, it refuses without a terminal to ask, and it only ever exports what your grants already let you read. Import validates the *whole* document before writing anything — a bad path or duplicate stops the lot rather than leaving eleven of twelve entries applied. Treat an export as a live credential: it is plaintext, and a copy of it is a copy of all of them.

Exit codes are part of the contract too — `0` success, `1` refused, `2` usage — so `set -e` pipelines can tell "permission denied" from "bad argument," and the CLI never prompts when stdin isn't a terminal.

---

## Deploying

The container image is built on `scratch` — no shell, no curl — and its `HEALTHCHECK` runs `cofferd healthcheck`, the binary probing itself. CI builds the multi-arch (`amd64` + `arm64`) image, runs fmt/vet/test/race/smoke, renders and validates manifests, and rolls them out through ArgoCD. Two probes, deliberately: `/healthz` liveness doesn't touch the database, while `/readyz` pings it — a Postgres blip should drain traffic, not restart pods that can't fix an unreachable database by restarting.

Tenant isolation has one honest boundary: stronger isolation than prefix grants plus namespaces — separate databases or master keys per team — means running two `cofferd` instances. One instance doesn't model that, by design.

---

## Why "smaller in scope" is the point

There's no shortage of secrets tooling. Most of it is excellent, and most of it is a platform you'll operate. I wanted the core loop — authenticate, grant by path, encrypt with a story I can explain, mint without seeing, lease, transit, audit — in something you can run on SQLite in ten seconds, read end-to-end, and still reach for when the answer really is "just give me a box for the valuables."

If that's the shape you're after, take a look at [Coffer](https://github.com/rahulkj/coffer). Check the repo's license terms before using it, and — like any secrets store — keep the master key backed up somewhere that is *not* the repository.

Enjoy!