---
sidebar_position: 1
---

# MPE Engine

**Multi-Policy Engine (MPE)** is a new architectural component of zBLD, the DNS security engine powering OpenBLD.net.

MPE is designed to run multiple independent DNS filtering policies within a single engine, while sharing the underlying DNS infrastructure.

:::info Experimental
MPE is currently undergoing pre-production testing and preparation for production migration.
:::

## Main Goals

- Consolidate multiple DNS filtering instances.
- Reduce infrastructure complexity.
- Provide independent DNS filtering policies.
- Maintain policy and cache isolation.
- Enable dynamic policy updates without service restarts.
- Provide a foundation for custom DNS security profiles.

## Architecture

Traditional DNS filtering deployments may require a separate service instance for each filtering policy. MPE introduces a different approach:

- One DNS engine.
- Multiple independent policies.
- Shared DNS infrastructure.
- Isolated policy contexts.

```mermaid
flowchart TD
    A["DoH / DoT Clients"] --> B[zBLD MPE]
    B --> C["SNI Policy Router"]
    C --> D["ADA / Base Policy"]
    C --> E[RIC]
    C --> F[HaGeZi]
    C --> G[OISD]
    D --> H["Shared DNS Infrastructure"]
    E --> H
    F --> H
    G --> H
```

## Policy Routing

MPE uses TLS Server Name Indication (SNI) to associate incoming encrypted DNS requests with their corresponding filtering policies.

This allows different DNS endpoints to operate within a single zBLD instance.

Policy routing is designed for DNS over HTTPS (DoH) and DNS over TLS (DoT).

## Policy Modes

| Mode | Description |
| --- | --- |
| Extend | Extends the base policy with additional filtering rules. |
| Replace | Uses an independent filtering policy instead of the base filtering policy. |

These modes allow both complementary and independent filtering configurations.

## Policy Isolation

Each policy can maintain its own:

- Domain filtering rules.
- Allow and block lists.
- Permanent rules.
- RuleSet snapshots.
- Cache namespace.

Cache namespace isolation is designed to prevent policy-specific cached results from affecting other policies.

## Atomic RuleSet Updates

MPE builds upon the atomic RuleSet architecture of zBLD. Filtering rules are organized into immutable snapshots that can be replaced atomically.

This approach enables:

- Consistent rule generations.
- Dynamic policy updates.
- Local and remote filtering lists.
- Hot-Reload without restarting the DNS engine.

## Experimental Policies

| Policy | Mode | Description |
| --- | --- | --- |
| ADA | Base | OpenBLD adaptive filtering. |
| RIC | Extend | Additional restrictive filtering. |
| HaGeZi | Replace | Independent HaGeZi-based filtering. |
| OISD | Replace | Independent OISD-based filtering. |

Third-party filtering lists remain independent projects maintained by their respective authors.

## Infrastructure Consolidation

One objective of MPE is to consolidate multiple DNS filtering instances into a single zBLD process where appropriate.

Expected benefits include:

- Reduced memory duplication.
- Fewer service instances.
- Simplified infrastructure management.
- More efficient resource utilization.
- Simplified deployment of new DNS policies.

Actual performance and resource utilization improvements will be evaluated during production migration.

## Current Status

As of December 2026:

- Multi-policy architecture implemented.
- SNI-based policy routing tested.
- Extend and Replace modes tested.
- Policy and cache isolation tested.
- Dynamic policy updates tested.
- Production migration in preparation.

## Future Development

MPE provides an architectural foundation for:

- Additional public DNS profiles.
- Custom DNS filtering policies.
- Enterprise DNS security.
- Policy-specific analytics.
- Multi-tenant DNS security environments.

---

**One DNS Engine. Multiple Independent Policies. Shared Infrastructure.**
