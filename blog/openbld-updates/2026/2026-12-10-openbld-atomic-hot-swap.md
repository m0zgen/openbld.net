---
slug: openbld-atomic-hot-swap
title: "🚀 Atomic Hot Swap in zBLD: Updating Millions of Domains on the Fly"
date: 2026-12-10
authors: [sysadminkz]
keywords: [openbld, zbld, dns]
tags: [openbld, zbld, dns, updates, 2026]
description: "How zBLD updates DNS allowlists and blocklists under live traffic using immutable rule snapshots."
image: images/openbld-atomic-hot-swap.webp
---

![Atomic Hot Swap in zBLD](images/openbld-atomic-hot-swap.webp)

The latest release of zBLD, the DNS filtering engine behind OpenBLD.net and the DoNS enterprise platform, can update lists containing millions of domains while continuing to serve DNS traffic.

{/* truncate */}

## One consistent snapshot per list

zBLD builds exact domain rules, suffix rules such as `@example.com`, and regular expressions grouped by top-level domain into an immutable `RuleSet`. The allowlist and blocklist each have their own snapshot. Within a single check, zBLD reads all three rule types from the same version of that snapshot.

## Build in the background, publish atomically

1. **Download.** zBLD fetches list files and `.bldz` feeds in parallel.
2. **Build.** The loader assembles a new `RuleSet` in the background while DNS requests continue to use the active snapshot.
3. **Publish.** `atomic.Pointer.Store` switches the active pointer to the new snapshot in one operation. Subsequent checks can use the new rules immediately, while checks already in progress can finish with the snapshot they loaded.

When a successful reload removes a domain from every source that contained it, the rule disappears from the active snapshot without a service restart.

## Keep serving through failed updates

If a periodic reload fails while downloading a source, reading a file, or decrypting a BLDZ feed, zBLD keeps serving requests with the active rules. It publishes the replacement only after the load completes successfully.

## Allowlist precedence and startup warmup

Allowlist checks take precedence over blocklist checks. At startup, zBLD can load cached rules from disk before opening its listeners on ports `53`, `443`, and `853`.

The release is rolling out across OpenBLD.net nodes and is included in the current DoNS build.

[Learn more about OpenBLD.net](https://openbld.net)
