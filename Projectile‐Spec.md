Tags: **[baseline]** from the original design; **[carried-forward proposal]** an older proposal, not yet approved; **[proposed]** a newer proposal, not yet approved; **[open]** unresolved decision.

## 1. Movement equations

### 1.1 Unguided straight shots (U02, U03, U04, U05, U07, U08)

Velocity is fixed at launch; no in-flight updates.

```text
v  = launch_direction * initial_speed_mps
p' = p + v * dt
```

`forward_acceleration_mps2 = 0` and `max_speed_mps` blank for all these units; speed is the constant `initial_speed_mps`.

### 1.2 Guided shots (U06)

Heading and speed are updated separately: steering changes the heading ([§2](#2-guidance-lifecycle)), forward acceleration changes the speed.

```text
speed(t+dt) = min(speed(t) + forward_acceleration_mps2 * dt, max_speed_mps)
heading     = current flight direction (modified only by the guidance update in §2)
v          = heading * speed(t+dt)
p'         = p + v * dt
```

Initial state: `v0 = launch_direction * initial_speed_mps`. If guidance is inactive (before `guidance_delay_s` or after target loss), heading is unchanged and only the speed update applies.

### 1.3 Integration

**[open]** Simulation timestep is undefined (decision [D-01](Implementation%E2%80%90Decisions#d-01-simulation-timestep-open)). The equations above are specified at the integration-step level; an implementation MUST select a fixed timestep (or fixed-substep) and document it.

Reference accuracy: with a fixed `dt`, projectile displacement error over one step is O(dt²). A swept-arc test for high-speed shots (U08, 400 m/s) needs the swept length `v * dt` included in the collision query.

## 2. Guidance lifecycle

Applies only to `GuidedProjectile` (U06). Non-guided weapons do not execute this state machine.

```text
[state machine per ProjectileInstance]
PendingGuidance --delay expires--> Steering --target lost OR destroyed--> Terminal (straight, no steering)
                    |                |
                    |                +--> guidance_duration expires --> Terminal
                    +--> (lifetime or travel limit expires) --> Expired
```

On entering `Terminal` the non-steering state **latches**: the projectile never resumes steering, even if the target reappears, because `retargeting_allowed = false`.

```text
update_guidance(p, dt):                         # turn-rate-limited steering [carried-forward proposal]
    if p.state == Terminal: return              # latched; no steering ever resumes
    if p.age < guidance_delay_s: return         # before delay: fly launch direction
    if p.current_target == null or not p.current_target.alive:
        p.state = Terminal                       # latch; continue on current heading
        return
    # PredictiveInterception (CSV guidance_mode):
    intercept = predict_intercept_position(p, p.current_target)
    desired   = normalize(intercept - p.position)
    current   = normalize(p.velocity)
    max_turn  = turn_rate_deg_s * (π / 180) * dt
    new_dir   = rotate_toward(current, desired, max_turn)
    p.velocity = new_dir * p.speed               # heading updated; speed handled by §1.2
```

- **[carried-forward proposal]** Steering is turn-rate-limited: heading rotates toward the desired direction at most `turn_rate_deg_s` per second. Speed is controlled separately by `forward_acceleration_mps2` / `max_speed_mps`.
- `retargeting_allowed = false`: after target loss the projectile continues in its current direction.
- `target_loss_behavior = ContinueStraight`: on target death, steer no further.

**Guidance duration** is a specification-owned rule, not a CSV column: steering is active from `guidance_delay_s` until the projectile expires (lifetime or travel limit) or the target is lost, whichever is first. See the data dictionary for fields that are specification constants versus CSV columns.

### 2.1 Predictive interception

`guidance_mode = PredictiveInterception` defines one function with one contract:

```text
predict_intercept_position(projectile, target) -> world-space position

desired_heading = normalize(intercept_position - projectile.position)
```

The prediction reads the projectile's **current** speed, acceleration, and speed cap (not its launch-time values, because the Interceptor accelerates during flight) plus the target's current position and velocity. The prediction method (iterative refinement, closed-form approximation, or single first guess) is implementation-defined; the turn-rate limit in [§2](#2-guidance-lifecycle) keeps steering physically valid regardless of prediction accuracy. The intercept calculation is a **steering decision**, not a collision test; the projectile still needs to physically reach and collide.

### 2.2 Interceptor flight parameters (analytical check)

Reference values from the CSV (not an acceptance requirement; collision behavior is separate):

- Initial speed 50 m/s, forward acceleration 100 m/s², max speed 120 m/s, turn rate 240°/s.
- Travel limit 200 m: the missile covers 200 m at approximately t = 1.87 s, expiring by travel limit before its 2.5 s lifetime.

```text
distance(t) = ∫₀ᵗ v(τ) dτ where v(τ) = min(50 + 100τ, 120)
solve distance(t) = 200  →  t ≈ 1.87 s
```

- A 55 m-away target retreating directly at 20 m/s: intercept solution `distance(t) = 55 + 20t` gives t ≈ 0.79 s, distance traveled ≈ 71 m. Analytical check only; turning and collision are not modeled here.

## 3. Scripted arcs (U09 Sky Bomber, U10 Artillery Platform)

**[carried-forward proposal]** The arc is authored, not gravity-simulated (`gravity_scale = 0`). The endpoint is locked at launch.

```text
C(u)  = LaunchPoint + u*(ImpactPoint - LaunchPoint) + 4*h*u*(1-u)*WorldUp
C'(u) = (ImpactPoint - LaunchPoint) + 4*h*(1-2u)*WorldUp
0 <= u <= 1
```

- `LaunchPoint` includes the launcher's actual position, including altitude for Air units.
- `ImpactPoint` is the target's position at the moment of firing. It MUST NOT update if the target moves or dies afterward.
- `h` is `arc_height_m`.
- Runtime velocity is `C'(u)` normalized to the configured speed: the projectile advances by **accumulated arc length**, not by constant increments of `u`.

### 3.1 Arc-length advancement

`C'(u)` is affine in `u`, so `|C'(u)|` is the square root of a quadratic and the arc length admits **analytic** integration (a closed form involving `asinh` or equivalent). A conformant implementation MAY use the closed form or numerical quadrature; both are correct. Reference implementation: numerical quadrature into a lookup table (LUT) plus interpolation for inversion.

```text
arc_length(u) = ∫₀ᵘ |C'(t)| dt
u(t+dt)      = arc_length⁻¹(arc_length(u) + speed * dt)
```

The specification does not mandate a method or table size; an implementation MUST document its choice and expected error. **[open]** Accuracy bound is left to the implementation (decision [D-11](Implementation%E2%80%90Decisions#d-11-arc-length-lut-accuracy-open)).

### 3.2 Bounded path length

The path length of this curve is bounded above by `chord + 2*h`:

```text
L = |ImpactPoint - LaunchPoint| + 2*h
```

Verification of expiry headroom:

| Unit | max range (chord) | arc height | L (upper bound) | flight time at speed | lifetime | travel limit | OK |
|---|---:|---:|---:|---:|---:|---:|---|
| U09 | 85 m | 20 m | 125 m | 2.78 s @ 45 m/s | 5.0 s | 200 m | yes |
| U10 | 130 m | 30 m | 190 m | 3.45 s @ 55 m/s | 6.0 s | 260 m | yes |

## 4. Collision

**[open]** Model hitboxes are undefined (decision [D-06](Implementation%E2%80%90Decisions#d-06-collision-geometry-and-hitboxes-open--implementation-blocker)). Collision is specified as an **interface**, not a concrete geometry:

```text
query_collision(start: Vector3, end: Vector3, radius: float, layer: Layer) -> hit | miss
```

An implementation MUST satisfy:

- The query is a **swept segment/sphere query**: it returns the first hit along the swept path `start → end` (not endpoint-only overlap). This is mandatory for U08 (400 m/s) and for arcs.
- Hits are reported for enemy-team models only; friendly models do not collide with the projectile.
- The `radius` is `collision_radius_m` (the projectile's own collision radius). Target-side dimensions are unspecified until hitboxes are decided.
- **[proposed]** The direct target is always included in the detonation set (see [Combat Rules §7](Combat%E2%80%90Rules#7-splash)) — collision does not need to be reported separately from the splash filter.
- Melee attacks bypass this interface entirely (no projectile spawns).

**[open]** Exact hit geometry (sphere vs sphere vs capsule) is not mandated here; see decision [D-06](Implementation%E2%80%90Decisions#d-06-collision-geometry-and-hitboxes-open--implementation-blocker). The swept-segment requirement above constrains correctness, not implementation choice.

## 5. Expiry and detonation

Per projectile:

```text
age              = seconds since spawn
distance_traveled = ∫ |v| dt
expired = (age >= lifetime_s)
         OR (distance_traveled >= max_travel_m) if max_travel_m is set
```

- **[carried-forward proposal]** If both `lifetime_s` and `max_travel_m` are set, the projectile expires at whichever is reached first. There is no precedence; both are checked.
- **[baseline]** For melee, no projectile exists and no expiry applies.

### 5.1 Within-step expiry boundary *(proposed)*

An implementation MUST NOT advance a projectile a full timestep past an expiry boundary and then award a collision that occurred after expiry. Advancement is bounded by the earliest time boundary; every term is a **duration**:

```text
permitted_dt = min(
    requested_dt,
    lifetime_s - age,
    time_to_remaining_travel_budget(projectile),   # uses the movement integrator, incl. acceleration and speed cap
    time_to_arc_endpoint(projectile)               # ScriptedArc only; remaining arc length / constant speed; otherwise +inf
)
```

`time_to_remaining_travel_budget` MUST be computed with the selected movement integrator (including forward acceleration and the speed cap) — dividing remaining distance by current speed is valid only for constant-speed movement and can permit travel beyond the budget for accelerating projectiles. Collision is then queried along the permitted path segment only:

- For arcs, the query follows curve segments consistent with the documented approximation error; it MUST NOT be a single chord across an arbitrarily large step.
- A collision that would occur beyond the boundary is not awarded; the projectile expires.
- Events with different times are resolved chronologically. When a collision time and an expiry-boundary time are **equal**, the tie is **[open]** (decision [D-16](Implementation%E2%80%90Decisions#d-16-equal-collision-and-expiry-event-times-open)).

### 5.2 Detonation rule (siege arcs)

For `trajectory_mode = ScriptedArc`:

- Detonation on **first valid collision** with a target in a layer the weapon can damage, OR on **arrival at the locked `ImpactPoint`**, whichever occurs first.
- The `ImpactPoint` does not update on target movement or death.

### 5.3 Straight-shot collision resolution *(proposed)*

For `trajectory_mode = Straight`: on the first valid collision, resolve **one detonation victim set** per [Combat Rules §7](Combat%E2%80%90Rules#7-splash) (a single model if `splash_radius = 0`; the splash-filtered set if `splash_radius > 0`), then **remove the projectile**. `piercing_count = 0` for every unit, so a projectile never continues past its first hit. If no collision occurs before expiry, the projectile is removed with no damage event.

## 6. Per-unit summary table

All values below are copied from `unit_stats.csv` at runtime. Do not hardcode. If this table disagrees with the CSV, the CSV wins.

| Unit | attack_type | initial_speed_mps | forward_accel_mps² | max_speed_mps | lifetime_s | max_travel_m | collision_radius_m | turn_rate_deg_s | trajectory_mode | arc_height_m | target_leading |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|---:|---|
| U01 Scout Swarm | Melee | — | — | — | — | — | — | — | — | — | — |
| U02 Rifle Squad | UnguidedProjectile | 180 | 0 | — | 1.0 | 90 | 0.05 | — | Straight | — | true |
| U03 Auto Cannon | UnguidedProjectile | 140 | 0 | — | 1.0 | 80 | 0.12 | — | Straight | — | true |
| U04 Shield Guard | UnguidedProjectile | 80 | 0 | — | 0.5 | 25 | 0.15 | — | Straight | — | true |
| U05 Fast Raider | UnguidedProjectile | 140 | 0 | — | 0.5 | 40 | 0.10 | — | Straight | — | true |
| U06 Interceptor | GuidedProjectile | 50 | 100 | 120 | 2.5 | 200 | 0.15 | 240 | Straight | — | true |
| U07 Field Support | UnguidedProjectile | 120 | 0 | — | 1.0 | 60 | 0.10 | — | Straight | — | true |
| U08 Railgun | UnguidedProjectile | 400 | 0 | — | 0.5 | 130 | 0.08 | — | Straight | — | true |
| U09 Sky Bomber | UnguidedProjectile | 45 | 0 | — | 5.0 | 200 | 0.25 | — | ScriptedArc | 20 | false |
| U10 Artillery Platform | UnguidedProjectile | 55 | 0 | — | 6.0 | 260 | 0.35 | — | ScriptedArc | 30 | false |

Additional Interceptor-only fields (from CSV):

```text
guidance_delay_s: 0.05
guidance_mode: PredictiveInterception
retargeting_allowed: false
target_loss_behavior: ContinueStraight
```

## 7. CSV data dictionary

`unit_stats.csv` is the authoritative numeric configuration. Conventions:

- **Nulls:** a blank cell means the field is not applicable to that unit's attack type, unless the field explicitly defines a shared default below. Projectile defaults never apply to a melee attack. This is the single convention used throughout; [Unit Design Document](Unit-Design-Document) states the same rule.
- **Defaults are field by field.** Only the fields with an explicit shared default below take that default when blank; other blank projectile fields are simply not applicable.
- **Specification-owned constants:** fields that are not CSV columns at all (Inherited Velocity, Splash Falloff, Guidance Duration) are defined once in this specification and apply as written; they are not blank CSV cells.
- **`target_leading`:** boolean `true`/`false`. `true` for guided means predictive aiming at launch; in-flight guidance is specified by the guidance columns and the guidance-duration rule.
- **`target_loss_behavior`:** guided only (`ContinueStraight`). Blank for unguided or melee; siege arcs retain their locked endpoint by rule.
- **`projectile_hp`:** blank for every projectile; no interception HP exists.
- Boolean fields are `true`/`false` strings. Enum fields are written as shown.
- The guidance-duration rule is defined in this specification, not as a CSV column.

### 7.1 Shared defaults (apply when a field is blank AND the field has a default)

| Field | Default when blank |
|---|---|
| `launch_spread_deg` | 0 |
| `aim_point_scatter_m` | 0 |
| Inherited Velocity (not a CSV column) | 0 |
| Gravity Scale | 0 |
| Splash Falloff (not a CSV column) | flat: full inside radius, zero outside |
| `piercing_count` | 0 |
| `interceptable` | false |
| Projectile HP | not used (CSV column, always blank) |
| `retargeting_allowed` | guided only: `false` (no default applies to unguided or melee) |

### 7.2 Columns

| Column | Type / units | Notes |
|---|---|---|
| `unit_id` | string | Stable ID, U01–U10 |
| `name` | string | Display name |
| `cost` | integer | Purchase resource |
| `squad_size` | integer | Models per purchase |
| `roles` | string | Comma-separated tags; metadata only |
| `unit_layer` | enum | `Ground` or `Air`; the layer the unit occupies |
| `target_layer` | enum | `Ground`, `Air`, or `Both`; layers the weapon can hit |
| `footprint_w`, `footprint_d` | integer | Placement grid cells; see [Deployment and Placement](Deployment%E2%80%90and%E2%80%90Placement) |
| `hp` | integer | Health per model, in damage units |
| `armor` | integer | Flat damage subtracted per hit, in damage units |
| `shield_hp` | integer or blank | Extra health depleted before HP; blank means no shield |
| `move_speed` | number, m/s | Ground or air movement speed |
| `range` | number, m | Maximum weapon firing distance (3D straight-line) |
| `damage` | integer, damage units | Damage per hit before armor and shields |
| `attack_interval` | number, s | Time between attacks; must be > 0 |
| `hits_or_shots_per_attack` | integer | Replaces the legacy `Projectiles per Attack`; melee uses the same field |
| `splash_radius` | number, m | 0 means single-target damage |
| `attack_type` | enum | `Melee`, `UnguidedProjectile`, `GuidedProjectile` |
| `initial_speed_mps` | number, m/s | Blank for melee |
| `forward_acceleration_mps2` | number, m/s² | 0 for constant-speed shots; blank for melee |
| `max_speed_mps` | number, m/s | Blank means not applicable (constant speed) |
| `lifetime_s` | number, s | Blank for melee |
| `max_travel_m` | number, m | Blank for melee; see expiry rules |
| `collision_radius_m` | number, m | Blank for melee |
| `gravity_scale` | number | 0 for every current projectile |
| `turn_rate_deg_s` | number, deg/s | Guided only |
| `guidance_delay_s` | number, s | Guided only |
| `guidance_mode` | enum | `PredictiveInterception`; guided only |
| `aim_point_scatter_m` | number, m | 0 everywhere by shared default |
| `launch_spread_deg` | number, deg | 0 everywhere by shared default |
| `piercing_count` | integer | 0 everywhere |
| `interceptable` | boolean | `false` everywhere |
| `projectile_hp` | blank | CSV column that is always blank; no interception HP exists |
| `trajectory_mode` | enum | `Straight` or `ScriptedArc` |
| `arc_height_m` | number, m | Siege units only |
| `retargeting_allowed` | boolean or blank | `false` where set |
| `target_loss_behavior` | enum | `ContinueStraight`; guided only, blank otherwise |
| `target_leading` | boolean | See normalization note above |
