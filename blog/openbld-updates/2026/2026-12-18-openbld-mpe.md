---
slug: openbld-mpe-engine
title: "🚀 OpenBLD.net: One DNS Engine — Multiple Independent Policies"
date: 2026-12-17
authors: [sysadminkz]
keywords: [openbld, zbld, mpe, dns, doh, dot, cybersecurity, multi-policy-engine]
tags: [openbld, zbld, mpe, dns, cybersecurity, 2026]
description: "Introducing the zBLD Multi-Policy Engine (MPE), a new DNS security architecture with independent filtering policies, isolated caches, atomic rule updates, and shared infrastructure."
image: images/openbld-mpe.webp
---

![zBLD Multi-Policy Engine Architecture](images/openbld-mpe.webp)

Introducing **zBLD MPE (Multi-Policy Engine)** — the next architectural milestone of OpenBLD.net.

Independent filtering policies, isolated caches, atomic rule updates, and shared DNS infrastructure — all within a single DNS engine.

Pre-production tests have passed successfully. Production migration is scheduled for next week.

{/* truncate */}

## The evolution of zBLD

Over the past few years, zBLD, the DNS security engine behind OpenBLD.net and the DoNS enterprise platform, has evolved significantly.

Its development has focused on several fundamental areas:

- High-performance DNS processing.
- Efficient domain filtering.
- Dynamic rule management.
- Atomic RuleSet updates.
- Infrastructure reliability.
- Preventive cybersecurity.

The next step is to bring multiple independent filtering policies together within a single engine.

This is where the Multi-Policy Engine comes in.

## From multiple instances to a single engine

Traditionally, independent DNS filtering policies may require separate DNS engine instances.

Each instance maintains its own filtering rules, cache, configuration, and runtime resources.

As the number of policies grows, this architecture becomes more complex to maintain.

MPE introduces a different approach:

- One DNS engine.
- Multiple independent filtering policies.
- Isolated policy contexts.
- Shared DNS infrastructure.

Instead of deploying a separate zBLD process for every filtering profile, multiple policies can coexist within a single process.

## SNI-based policy routing

MPE uses TLS Server Name Indication (SNI) to associate encrypted DNS traffic with the corresponding policy.

Different DNS endpoints can therefore be served by the same zBLD instance while applying different filtering rules.

This architecture supports:

- DNS over HTTPS (DoH).
- DNS over TLS (DoT).

The policy router determines the appropriate filtering context for incoming requests.

## Extend and Replace

Not every DNS filtering policy needs to operate in the same way.

MPE introduces two policy modes:

| Mode | Description |
| --- | --- |
| Extend | Extends the base filtering policy with additional policy-specific rules. |
| Replace | Uses an independent filtering policy instead of the base filtering policy. |

The Extend mode allows policies to build upon existing filtering rules.

The Replace mode enables alternative filtering configurations with independent rule sets.

## Policy and cache isolation

Running multiple policies within a shared process introduces an important architectural requirement: policy isolation.

A filtering decision made under one policy must not unintentionally affect another policy.

MPE addresses this through policy-specific rule contexts and isolated cache namespaces.

This allows different policies to produce different filtering results for the same domain while sharing the underlying DNS engine.

## Atomic RuleSet updates

MPE builds upon the existing atomic RuleSet architecture of zBLD.

Filtering rules are organized into immutable snapshots that can be replaced atomically.

New rules can be prepared in the background while DNS traffic continues to use the active snapshot.

Once the replacement is ready, it can be published without restarting the DNS engine.

This architecture supports dynamic policy management and Hot-Reload of filtering lists.

Read more about the underlying technology:

[Atomic Hot Swap in zBLD: Updating Millions of Domains on the Fly](/blog/openbld-atomic-hot-swap)

## Experimental policies

The initial pre-production environment includes several filtering configurations.

| Policy | Mode |
| --- | --- |
| RIC | Extend |
| HaGeZi | Replace |
| OISD | Replace |

These policies are being evaluated within the same zBLD engine.

The architecture is also designed to provide a foundation for additional system policies and individual user policies.

HaGeZi and OISD are independent filtering projects maintained by their respective authors.

## Infrastructure consolidation

One of the main engineering objectives of MPE is infrastructure consolidation.

Moving from multiple independent DNS engine instances to a shared process is expected to provide several operational benefits:

- Reduced duplication of runtime resources.
- More efficient memory utilization.
- Fewer service instances.
- Simplified deployment and maintenance.
- More flexible policy management.

However, actual resource savings and performance improvements must be measured under real production traffic.

The upcoming migration will provide an opportunity to evaluate these results.

## Pre-production validation

The initial pre-production testing phase has been completed successfully.

The following areas have been validated:

- SNI-based endpoint routing.
- Extend and Replace policy modes.
- Policy isolation.
- Cache namespace isolation.
- Dynamic rule updates.
- Local and remote filtering lists.
- Hot-Reload without restarting the DNS engine.

The next step is production migration and evaluation under real-world DNS traffic.

## Beyond public DNS profiles

MPE is not limited to the current public DNS filtering profiles of OpenBLD.net.

The architecture provides a foundation for further development in several areas:

- Additional public DNS profiles.
- Individual DNS filtering policies.
- Corporate DNS security.
- Policy-specific analytics.
- Multi-tenant DNS security environments.

These capabilities represent future development directions rather than a claim that all of them are already publicly available.

## What's next?

Production migration is scheduled for the week of December 21, 2026.

Following the migration, the focus will be on:

- Infrastructure stability.
- DNS processing latency.
- Memory and CPU utilization.
- Policy isolation under production traffic.
- Operational reliability.

The results will help determine the next stages of MPE development.

If you experience any issues during or after the migration, please feel free to reach out.

## Technology details

MPE is currently documented in the Experiments section of OpenBLD.net:

[OpenBLD.net — Experiments](https://openbld.net/docs/category/experiments/)

---

**One DNS Engine. Multiple Independent Policies. Shared Infrastructure.**

[Learn more about OpenBLD.net](https://openbld.net)
