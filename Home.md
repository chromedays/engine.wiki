Technical specification set for a round-based strategy autobattler. Players purchase units during a deployment phase; combat then runs autonomously to completion.

## Documents

| Page | Scope |
|---|---|
| [Unit Design Document](Unit-Design-Document) | Data model, entity contracts, unit lifecycle, configuration validation. **Start here.** |
| [Combat Rules](Combat%E2%80%90Rules) | Target selection, movement, attack cadence, volleys, damage pipeline, splash, test cases |
| [Projectile Spec](Projectile%E2%80%90Spec) | Movement equations, guidance, scripted arcs, collision interface, expiry, CSV data dictionary |
| [Deployment and Placement](Deployment%E2%80%90and%E2%80%90Placement) | Grid model, footprints, rotation, occupancy, spawn assignment |
| [Implementation Decisions](Implementation%E2%80%90Decisions) | Unresolved technical decisions (D-01 to D-19) and their implementation impact |
| [Unit Stats](Unit%E2%80%90Stats) | Authoritative per-unit values (`unit_stats.csv`) |

## Conventions

- Provenance tags: **[baseline]** from the original design; **[carried-forward proposal]** an older proposal, not yet approved; **[proposed]** a newer proposal, not yet approved; **[open]** unresolved (see [Implementation Decisions](Implementation%E2%80%90Decisions)).
- Units: distance in meters, time in seconds, damage and health in integer damage units.
