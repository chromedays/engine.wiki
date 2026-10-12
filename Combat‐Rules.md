Each rule carries a provenance tag:

- **[baseline]** from the original design.
- **[carried-forward proposal]** an older proposal; not yet approved.
- **[proposed]** a newer proposal; not yet approved.
- **[open]** unresolved; see [Implementation Decisions](Implementation%E2%80%90Decisions).

Units: distance in meters, time in seconds, damage and health in damage units (integers in the current CSV).

## 1. Layers and target validity

A weapon declares `target_layer` in `{Ground, Air, Both}`. A unit occupies `unit_layer` in `{Ground, Air}`.

```text
is_valid_target(attacker, candidate):
    candidate.alive
    AND candidate.team != attacker.team
    AND (attacker.target_layer == Both OR attacker.target_layer == candidate.unit_layer)
```

- **[baseline]** A weapon MUST NOT damage a target in a layer it does not declare.
- **[baseline]** `Both` treats Ground and Air targets equally. Layer is not a selection priority.
- **[baseline]** `Anti-Air` in `roles` is metadata and does not alter selection.
- **[proposed]** Splash and direct damage affect enemy-team models only (friendly fire is not modeled). See decision [D-09](Implementation%E2%80%90Decisions#d-09-friendly-fire-proposed).

## 2. Target selection

- **[baseline]** A model attacks the nearest valid target within `range`.
- **[baseline]** When its target dies or becomes invalid, the model selects a new nearest valid target.
- **[baseline]** If no valid target is within range, the model moves toward the nearest valid target.
- **[proposed]** Distance is 3D Euclidean distance between model centers. Hitbox-edge distance is not used because model dimensions are undefined (decision [D-06](Implementation%E2%80%90Decisions#d-06-collision-geometry-and-hitboxes-open--implementation-blocker)).
- **[open]** Tie-breaking when two candidates are equidistant (decision [D-03](Implementation%E2%80%90Decisions#d-03-equal-distance-target-tie-breaking-open)). A stable runtime instance identifier is required to break ties between models of the same unit; `unit_id` alone is not unique per model.

The search finds the nearest valid enemy **regardless of distance**; the `range` comparison then decides whether to attack that enemy or move toward it. These are two separate steps:

```text
TargetCandidate { model: ModelInstance, distance_m: number }

find_nearest_valid_enemy(model) -> TargetCandidate | null:
    best = null
    for c in enemies where is_valid_target(model, c):     # NOT range-limited
        d = distance(model.position, c.position)
        if best == null or d < best.distance_m: best = TargetCandidate(c, d)
    return best

acquire(model):
    nearest = find_nearest_valid_enemy(model)
    if nearest == null:                  state = NoTarget    # hold position
    elif nearest.distance_m <= model.range: lock(nearest.model); state = Attacking
    else:                                state = Seeking      # move toward nearest.model
```

Callers lock or move toward `result.model` and compare `result.distance_m`. This contract is identical in [Unit Design Document](Unit-Design-Document).

`range` for a weapon is the maximum distance at which a model may lock a target and fire. It is a 3D distance and is independent of the projectile's `max_travel_m`.

## 3. Movement

- **[baseline]** Units move toward a valid target if none is in range.
- **[baseline]** Ranged units MUST stop moving when a valid target is within `range`.
- **[baseline]** `U01 Scout Swarm` (`attack_type = Melee`) has `range = 6` and applies damage when a target is within that range; the range value is the trigger. No separate contact test is added.
- **[open]** Pathing and inter-model collision avoidance during movement are undefined (decision [D-19](Implementation%E2%80%90Decisions#d-19-pathing-and-inter-model-collision-avoidance-open)). Air-unit altitude is undefined (decision [D-08](Implementation%E2%80%90Decisions#d-08-air-altitude-open--implementation-blocker)).

Move speed is `move_speed` in m/s. Movement integration is implementation-defined.

## 4. Attack cadence

```text
interval        = attack_interval                         (s, > 0)
attacks_per_s   = 1 / attack_interval
```

- **[baseline]** Attack rate is controlled solely by `attack_interval`; there is no separate attack-speed stat.
- **[open]** Timing of the first attack after target acquisition, and cooldown behavior on target change (decisions [D-02](Implementation%E2%80%90Decisions#d-02-first-attack-timing-open), [D-04](Implementation%E2%80%90Decisions#d-04-cooldown-behavior-on-target-change-open)).

Diagnostic DPS (not an authored value, not stored in the CSV):

```text
raw_dps_per_model = damage * hits_or_shots_per_attack / attack_interval
raw_dps_squad     = raw_dps_per_model * squad_size           (all models alive and firing)
```

Raw DPS is before armor, shields, overkill, and missed or wasted shots.

## 5. Volleys

- **[baseline]** Each living model contributes its own weapon attack.
- **[proposed]** One attack by one model produces `hits_or_shots_per_attack` shots (or melee hits). All shots from that single attack target the enemy model selected by that model at the moment of attack. Shots are not split across targets. Different models of one squad MAY select different targets.
- **[baseline]** `Melee` attacks spawn **zero** `ProjectileInstance` objects; each melee hit is an immediate damage event.
```text
fire(model):
    t = model.current_target
    for i in 0 .. hits_or_shots_per_attack - 1:
        if attack_type == Melee:  emit DamageEvent(source=model, target=t, raw=damage)
        else:                     spawn Projectile(config, launch_from=model, target=t)
```

## 6. Damage pipeline

Applied to every damage event (direct hit, splash hit, or melee hit) against one model.

```text
apply_damage(model, raw):                    # raw: damage before mitigation, integer
    absorbed        = min(raw, model.shield)         # [proposed] shield absorbs raw damage first
    model.shield   -= absorbed
    overflow        = raw - absorbed
    if overflow <= 0:
        hp_damage = 0
    else:
        hp_damage = max(1, overflow - model.armor)   # [baseline] armor: flat, min 1, applied once to HP portion
    model.hp = max(0, model.hp - hp_damage)
    if model.hp == 0: destroy(model)
```

- **[baseline]** Armor subtracts a flat amount per hit; a hit that reaches HP deals at least 1 damage.
- **[baseline]** The minimum-one rule applies to damage per hit, never to remaining health.
- **[proposed]** Shield HP is depleted before HP. Armor applies only to the overflow that reaches HP, and only once. The original design did not define shield/armor interaction (decision [D-05](Implementation%E2%80%90Decisions#d-05-shield--armor-interaction-proposed)).
- **[open]** Shield regeneration is undefined; implementations MUST NOT regenerate shields until specified (decision [D-10](Implementation%E2%80%90Decisions#d-10-shield-regeneration-open)).
- Numeric type: all CSV damage and HP values are integers; the pipeline above is integer arithmetic. Implementations MUST NOT introduce fractional damage without updating this document.

## 7. Splash

`splash_radius = 0` means single-target damage. For `splash_radius > 0`:

```text
detonate(projectile, impact_point, direct_target_or_null):
    victims = { m in enemy models where
                  weapon.target_layer permits m.unit_layer
                  AND distance(m.position, impact_point) <= splash_radius }   # [proposed] flat, inclusive radius
    if direct_target != null and direct_target in layer-permitted set:
        victims.add(direct_target)                                            # direct target always included once
    for m in victims:                                                         # each model exactly once
        apply_damage(m, damage)
```

- **[proposed]** Falloff is flat: every victim takes full `damage`, outside the radius takes none.
- **[proposed]** A model that is both the direct hit and within the radius receives `apply_damage` **exactly once** per detonation. Direct damage and splash damage do not stack.
- **[baseline]** Splash only affects layers the weapon can target. A `Ground`-only explosion MUST NOT damage Air models.
- **[open]** Distance from impact point to a model is measured to its center because hitboxes are undefined ([D-06](Implementation%E2%80%90Decisions#d-06-collision-geometry-and-hitboxes-open--implementation-blocker)).

## 8. Test cases

Integer tests use exact equality. Each test lists provenance of the rules exercised.

### 8.1 Armor pipeline [baseline]

| ID | raw | armor | shield | expected `hp_damage` |
|---|---:|---:|---:|---:|
| A1 | 22 | 0 | 0 | 22 |
| A2 | 22 | 20 | 0 | 2 |
| A3 | 600 | 20 | 0 | 580 |
| A4 | 5 | 5 | 0 | 1 |
| A5 | 5 | 6 | 0 | 1 |

### 8.2 Scout hit sequence [baseline values]

Model: hp 45, armor 0, shield 0. Apply raw 22 three times.

| Hit | expected hp after | destroyed |
|---:|---:|---|
| 1 | 23 | false |
| 2 | 1 | false |
| 3 | 0 | true |

### 8.3 Shield cases [proposed rule] — model: shield 500, hp 2000, armor 20

| ID | pre-shield | raw | expected shield | expected hp |
|---|---:|---:|---:|---:|
| S1 full absorption | 500 | 50 | 450 | 2000 |
| S2 exact depletion | 500 | 500 | 0 | 2000 |
| S3 overflow | 500 | 600 | 0 | 1920 |
| S4 depleted shield | 0 | 600 | 0 | 1420 |

### 8.4 Railgun vs Shield Guard sequence [proposed shield rule]

Model: shield 500, hp 2000, armor 20. Apply raw 600 five times.

Expected hp after each impact: `1920, 1340, 760, 180, 0` (destroyed on the fifth). At constant firing distance the first and fifth impacts are `4 * attack_interval = 12.0 s` apart; this excludes projectile flight time and engagement delay and is not a time-to-kill.

### 8.5 Splash layer filter and once-only damage [baseline layer rule; proposed splash rule]

Setup: Sky Bomber (`target_layer = Ground`, `splash_radius = 7`, `damage = 300`) detonates at point P. Enemy models: G1 Ground at distance 0 (direct hit), G2 Ground at 6.9 m, G3 Ground at 7.1 m, A1 Air at 1.0 m. All armor 0, no shield, hp large.

Expected: `apply_damage` called once each for G1 and G2 with raw 300; zero calls for G3 (outside radius) and A1 (layer not permitted). G1 takes 300 once, not 600.

### 8.6 Per-model volley [proposed]

Setup: one Interceptor squad (`squad_size = 4`, `hits_or_shots_per_attack = 2`) with four living models, each having a valid target. One attack cycle fires.

Expected: 8 projectiles spawned in total; for each model, its two projectiles reference the same target handle.

### 8.7 Melee spawns no projectile [baseline]

Setup: Scout Swarm model with a target within 6 m; fire one attack.

Expected: 0 `ProjectileInstance` spawned; exactly `hits_or_shots_per_attack = 1` damage event with raw 7 emitted.
