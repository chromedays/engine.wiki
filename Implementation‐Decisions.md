Every item below is unresolved. Each carries an ID referenced from the other specifications. Recommended defaults are labeled where present; they are not approved requirements.

## D-01 Simulation timestep *(open)*

**Impact:** the integration-error and swept-collision requirements in [Projectile Spec §1](Projectile%E2%80%90Spec#1-movement-equations) and [§4](Projectile%E2%80%90Spec#4-collision). **Reference default:** fixed 60 Hz tick with fixed substeps for projectiles moving more than one hitbox per tick. Floating-point tests need a tolerance tied to this choice; there is no universal tolerance.

## D-02 First-attack timing *(open)*

**Impact:** does the first attack after target acquisition fire immediately or after one full `attack_interval`? The acceptance sequences in [Combat Rules §8.4](Combat%E2%80%90Rules#84-railgun-vs-shield-guard-sequence-proposed-shield-rule) assume the attacker's existing cadence and are unaffected by this choice. Must be fixed before any time-to-kill measurement.

## D-03 Equal-distance target tie-breaking *(open)*

**Impact:** the `find_nearest_valid_enemy` loop in [Combat Rules §2](Combat%E2%80%90Rules#2-target-selection). When two candidates have equal distance the choice is unspecified; any deterministic rule satisfies the spec. A random tie-break MUST NOT be used while determinism is being evaluated. Note that `unit_id` alone cannot break ties between multiple models of the same unit; a runtime instance identifier is required.

## D-04 Cooldown behavior on target change *(open)*

**Impact:** when a target dies mid-cadence and a new target is selected, does the model's attack cooldown reset to `attack_interval`, or continue from the last attack? Affects effective DPS of multi-target fights.

## D-05 Shield / armor interaction *(proposed)*

**Current proposed default:** shield absorbs raw damage first; armor applies once, only to the portion that reaches HP ([Combat Rules §6](Combat%E2%80%90Rules#6-damage-pipeline)). Not part of the original design; requires approval before becoming normative. Worked test cases are in [§8.3](Combat%E2%80%90Rules#83-shield-cases-proposed-rule--model-shield-500-hp-2000-armor-20).

## D-06 Collision geometry and hitboxes *(open — implementation blocker)*

**Impact:** the collision interface in [Projectile Spec §4](Projectile%E2%80%90Spec#4-collision) requires a swept segment/sphere query, but model hitboxes are undefined so the exact geometry (sphere vs capsule vs box) is not mandated. Also affects the splash distance test ([Combat Rules §7](Combat%E2%80%90Rules#7-splash)): center-point distance is the placeholder.

## D-07 Squad spawn spacing *(open — implementation blocker)*

**Impact:** the `spawn_points` function in [Deployment and Placement §5](Deployment%E2%80%90and%E2%80%90Placement#5-spawn-assignment) requires a `spacing_spec` that is not defined. Blocks deterministic squad layouts.

## D-08 Air altitude *(open — implementation blocker)*

**Impact:** U06 Interceptor and U09 Sky Bomber occupy an `Air` layer but no flight altitude is authored. Blocks arc validation from a real 3D launch point and blocks the Sky Bomber's arc-length verification.

## D-09 Friendly fire *(proposed)*

**Impact:** the current damage and splash specifications assume enemy-team-only models. Confirm this is intentional.

## D-10 Shield regeneration *(open)*

**Impact:** [Combat Rules §6](Combat%E2%80%90Rules#6-damage-pipeline) states shields do not regenerate. Whether Shield HP regenerates between combat rounds is undefined. No implementation should add regeneration until specified.

## D-11 Arc-length LUT accuracy *(open)*

**Impact:** [Projectile Spec §3.1](Projectile%E2%80%90Spec#31-arc-length-advancement) requires a numerically integrated arc-length lookup; the table size and interpolation tolerance are implementation choices. A conformant implementation MUST document the choice and its expected error.

## D-12 Determinism *(proposed)*

**Impact:** zero configured aiming randomness does **not** imply deterministic combat. Ordering ([Unit Design Document](Unit-Design-Document) per-tick order of operations), tie-breaking ([D-03](#d-03-equal-distance-target-tie-breaking-open)), timestep ([D-01](#d-01-simulation-timestep-open)), physics query ordering ([D-06](#d-06-collision-geometry-and-hitboxes-open--implementation-blocker)), and floating-point behavior all affect reproducibility. If bit-exact replays are a requirement, it must be stated explicitly and this decision closed.

## D-13 Melee damage delivery *(open)*

**Impact:** U01 Scout Swarm spawns no projectile and applies damage when a target is within its 6 m `range`. The physical mechanism (distance check each tick, contact trigger volume, or other) is an implementation choice; the 6 m trigger is normative.

## D-14 Scripted-arc collision semantics *(proposed, playtest-pending)*

**Impact:** the current rule is detonation on the first valid collision or endpoint arrival, whichever occurs first ([Projectile Spec §5.1](Projectile%E2%80%90Spec#51-within-step-expiry-boundary-proposed)). Testing should confirm mid-flight collision does not make siege units too reliable against moving targets; the fallback is endpoint-arrival-only detonation.

## D-16 Equal collision and expiry event times *(open)*

**Impact:** [Projectile Spec §5.1](Projectile%E2%80%90Spec#51-within-step-expiry-boundary-proposed) bounds advancement by the earliest expiry boundary and resolves events with different times chronologically, but does not define the outcome when a collision time and an expiry-boundary time are **equal**. An implementation MUST document its tie rule (for example: collision wins if the hit time is <= the expiry time).

## D-17 Placement cell size *(open — implementation blocker)*

**Impact:** [Deployment and Placement §1](Deployment%E2%80%90and%E2%80%90Placement#1-grid-model) takes `CellSize` as an explicit input because no value is authored. Blocks all grid-to-world conversions and range validation in cells.

## D-18 Grid release timing *(proposed)*

**Impact:** [Deployment and Placement §5](Deployment%E2%80%90and%E2%80%90Placement#5-spawn-assignment) proposes that footprints stay reserved until combat begins rather than being released at spawn, to prevent overlapping purchases during the deployment phase. Requires approval.

## D-19 Pathing and inter-model collision avoidance *(open)*

**Impact:** [Combat Rules §3](Combat%E2%80%90Rules#3-movement) does not define pathfinding or how models avoid intersecting each other while moving. Any implementation choice affects melee-range attainment and formation behavior.
