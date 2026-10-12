Requirements labeled *(proposed)* are not part of the original design and require approval before becoming normative.

## Related documents

| Document | Scope |
|---|---|
| [Combat Rules](Combat%E2%80%90Rules) | Target selection, movement, attack cadence, damage pipeline, splash |
| [Deployment and Placement](Deployment%E2%80%90and%E2%80%90Placement) | Grid coordinates, footprints, rotation, placement validation |
| [Projectile Spec](Projectile%E2%80%90Spec) | Movement equations, guidance, arcs, collision interface, expiry |
| [Implementation Decisions](Implementation%E2%80%90Decisions) | Unresolved technical decisions and their implementation impact |

## System overview

Round-based strategy autobattler. Players purchase units during a deployment phase; combat then runs autonomously to completion. All per-unit authored values live in [Unit Stats](Unit%E2%80%90Stats). This document defines the runtime object model, the configuration contract, and the unit state machine. It does not prescribe an engine, tick rate, or threading model.

**Known invariants (from the current CSV):**

- No aiming randomness is configured: `launch_spread_deg = 0` and `aim_point_scatter_m = 0` for every unit. This does **not** guarantee deterministic combat — see [Implementation Decisions](Implementation%E2%80%90Decisions).
- Exactly one unit (`U06 Interceptor`) uses `GuidedProjectile`; one (`U01 Scout Swarm`) uses `Melee`; the remaining eight use `UnguidedProjectile`.

## Entity model

```text
UnitDefinition        one CSV record; immutable after load
SquadInstance         one purchased squad; owns squad_size ModelInstances
ModelInstance         one model; HP, shield, transform, target handle, attack timer
WeaponInstance        one per model; reads config from its UnitDefinition
ProjectileInstance    created by a WeaponInstance on attack; movement + expiry state
```

**Ownership and lifetime:**

- `UnitDefinition` is created once at load and shared. A conformant implementation MUST NOT mutate it at runtime.
- `SquadInstance` MAY outlive individual `ModelInstance`s; combat continues while at least one model lives.
- `ModelInstance` owns its own HP, Shield HP, transform (position + orientation), current target handle, and attack cooldown timer. Two models in the same squad do not share HP.
- `WeaponInstance` spawns `ProjectileInstance` objects. A melee weapon (Scout Swarm) spawns **zero** projectiles; its attack resolves as an immediate damage event within its 6 m range. The range value is the damage trigger; there is no separate physical-contact requirement.

**Runtime state that is NOT configuration** (must not be serialized into `unit_stats.csv`):

```text
Position, Velocity
Age, DistanceTraveled
CurrentTarget, LastKnownTargetPosition
GuidanceActive
AttackCooldownRemaining
```

## Configuration contract

The CSV is the sole authoritative source for per-unit values. Column types, enums, units, blank-vs-zero semantics, and per-field defaults are specified in the [Projectile Spec data dictionary](Projectile%E2%80%90Spec#7-csv-data-dictionary). This section defines load-time behavior.

### Load-time validation *(proposed)*

An implementation MUST treat the following as **load errors** (fail fast; do not repair silently):

| Condition | Error |
|---|---|
| Duplicate `unit_id` | Load error |
| Malformed number in a numeric column | Load error |
| Unknown enum value | Load error |
| `attack_interval` <= 0 | Load error |
| `attack_type = GuidedProjectile` but `turn_rate_deg_s`, `guidance_delay_s`, or `guidance_mode` blank | Load error |
| `trajectory_mode = ScriptedArc` but `arc_height_m` blank | Load error |
| `trajectory_mode = Straight` but `arc_height_m` set | Load error |
| `attack_type = Melee` with any projectile column set | Load error |

### Blank versus zero

- A blank cell means "field not applicable to this attack type," **unless the field defines a shared default** — the single convention specified in the [Projectile Spec data dictionary](Projectile%E2%80%90Spec#7-csv-data-dictionary) applies throughout this document set.
- Zero means "the field is authored and equals zero" (e.g., `forward_acceleration_mps2 = 0` on a constant-speed shot; `armor = 0` on an unarmored unit).
- Blank `shield_hp` means no shield. `shield_hp = 0` is equivalent in effect but is not the authored form.

### Roles are metadata

The `roles` column is display/classification metadata only. It MUST NOT change AI, targeting, or movement behavior. The prototype has no per-role behavior hooks.

## Unit lifecycle

Reference state machine. An implementation MAY use more states as long as observable behavior matches the transition rules below. `Destroyed` is a **per-model** state: a squad remains in combat while any of its models lives.

```text
[Spawn]
   |
   v
NoTarget ------(valid target in range)------> Attacking
   |                                              |
   |                                              |
   +----(no target in range)----+                 |
   |                            |                 |
   v                            v                 v
Seeking ------(target enters range)--> Attacking <---+
   |                                           |
   |                                           | (target dies / invalid / leaves range)
   +<------------------------------------------+
   |
   v (this model reaches 0 HP)
ModelDestroyed   (squad destroyed only when every model reaches this state)
```

**Transition rules (normative, from the baseline targeting rules in [Combat Rules](Combat%E2%80%90Rules)):**

| From | Event | To | Action |
|---|---|---|---|
| `NoTarget` | Valid enemy exists within `range` | `Attacking` | Lock target; enter attack cycle |
| `NoTarget` | Valid enemy exists, none within range | `Seeking` | Move toward nearest valid enemy |
| `NoTarget` | No valid enemy exists | `NoTarget` | Hold position; do not move toward null |
| `Seeking` | Target enters range | `Attacking` | Stop moving; lock target |
| `Attacking` | Target destroyed or invalid | `NoTarget` | Release target handle |
| `Attacking` | Target moves out of `range` (still alive) | `Seeking` | Release target; resume movement toward it |
| any | This model's HP reaches 0 | `ModelDestroyed` | Remove model; squad persists while other models live |

**Unspecified** (recorded in [Implementation Decisions](Implementation%E2%80%90Decisions), not silently defaulted):

- Tick rate and mandatory tick ordering.
- First-attack timing after target acquisition (immediate or after one full `attack_interval`?).
- Cooldown behavior on target change (reset or continue?).
- Equal-distance target tie-breaking.
- Ordering of simultaneous attacks and deaths within one tick.

## Per-tick order of operations *(proposed reference)*

Scheduling (tick rate, ordering, simultaneity) is unresolved (decision [D-01](Implementation%E2%80%90Decisions#d-01-simulation-timestep-open)); the sequence below is a **reference algorithm**, not a mandated global order. An implementation MUST document any deviation in [Implementation Decisions](Implementation%E2%80%90Decisions).

```text
for each ModelInstance in deterministic iteration order:
    if model.destroyed: continue
    if model.current_target != null and not valid(model.current_target):
        model.current_target = null; state = NoTarget
    if model.current_target != null and distance(model, model.current_target) > range:
        model.current_target = null; state = Seeking
    if model.current_target == null:
        nearest = find_nearest_valid_enemy(model)        # -> TargetCandidate{model, distance_m} | null; NOT range-limited
        if nearest == null:
            state = NoTarget                             # hold position
        elif nearest.distance_m <= model.range:
            model.current_target = nearest.model; state = Attacking
        else:
            state = Seeking                              # move toward nearest.model
    if state == Attacking:
        if model.attack_cooldown <= 0:
            fire(model)                                  # spawns projectiles or melee damage events
            model.attack_cooldown = attack_interval      # reset ONLY on fire
    if state == Seeking:
        move_toward(model, find_nearest_valid_enemy(model).model)
    model.attack_cooldown = max(0, model.attack_cooldown - dt)

# Projectile update is a separate pass over ALL live projectiles,
# independent of whether their launcher is alive or destroyed:
for each ProjectileInstance (all owners):
    advance_by(p, dt)          # bounded by expiry and collision — see Projectile Spec
    resolve_collisions(p)       # see Projectile Spec
apply_pending_damage_events()   # see Combat Rules damage pipeline
```

Two `find_nearest_valid_enemy` calls appear above for clarity; an implementation SHOULD cache the result within one tick. Note the distinction: the search finds the nearest valid enemy **regardless of range**; the `range` comparison then decides whether to attack or seek that enemy.

## Data relationships

```text
unit_stats.csv
    |
    v
UnitDefinition (immutable)
    |
    +---> SquadInstance
            +---> ModelInstance[0..squad_size-1]
                    |
                    +---> WeaponInstance
                            |
                            +---> ProjectileInstance[0..*] (per volley)
```

**Cardinality notes:**

- `SquadInstance.squad_size` comes from `UnitDefinition.squad_size`. A squad of 1 has a single model and a single HP pool; there is no separate single-unit code path.
- `WeaponInstance.hits_or_shots_per_attack` determines how many `ProjectileInstance` objects one attack spawns (or, for melee, how many damage events one attack produces).
