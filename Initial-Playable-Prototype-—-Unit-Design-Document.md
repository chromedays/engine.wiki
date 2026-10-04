# Initial Playable Prototype — Unit Design Document

## Purpose

This document defines a simple, playable unit system for a round-based strategy autobattler. It is intended for an early prototype: the goal is readable battles, clear counters, and enough variety to test army composition, unit placement, and upgrade choices.

Keep the first version small. Every unit should have a clear job, a visible weakness, and at least one practical answer.

## Core Principles

- Units may have more than one role.
- A unit's role is its battlefield job, not just its stats.
- Expensive units should need protection or have a clear counter.
- Cheap units should remain useful through numbers, screening, and target saturation.
- Technologies should create meaningful choices, not only larger numbers.
- Players should be able to understand why they won or lost by watching the battle.

## Strategic Roles

A unit can have one primary role and any number of secondary roles.

| Role | Purpose | Typical traits | Common counter |
|---|---|---|---|
| Chaff / Screen | Absorb enemy shots and buy time for valuable units | Cheap, numerous, low HP, low damage | Splash damage and rapid multi-target attacks |
| Tank / Anchor | Hold the frontline and absorb concentrated damage | High HP, armor, shields, large body | Anti-tank damage, armor penetration, sustained focus fire |
| Chaff Clear | Efficiently kill numerous low-HP units | Splash, chain attacks, multiple projectiles, fast attacks | Durable targets, spread formations, long-range fire |
| Anti-Tank | Kill armored, shielded, or expensive units | High single-target damage, armor penetration, slow attacks | Chaff, flanking, disruption |
| Carry | Become a high-impact win condition with investment | Expensive, high damage or strong scaling, needs protection | Focus fire, flanking, siege, disruption |
| Support | Improve allies rather than dealing most of the damage | Shields, healing, buffs, targeting help | Flankers, artillery, EMP or disable effects |
| Control | Disrupt enemy movement, targeting, or abilities | Slow, stun, EMP, taunt, mines, zones | Range, cleanse/immunity if implemented, removing the controller |
| Siege | Pressure distant or protected targets | Long range, artillery, delayed blasts, area damage | Fast divers, spread formations, flanking |
| Flanker / Diver | Reach vulnerable backline targets | High speed, alternate deployment, burst damage | Defensive screens, short-range defenders, mines |

## Combat Layers

The initial prototype has two target layers:

- **Ground:** Standard walking or tracked units.
- **Air:** Flying units.

A weapon must explicitly state whether it can target Ground, Air, or Both. This creates simple composition decisions: an army that only attacks ground units is vulnerable to air units, while universal targeting should usually be less efficient or more expensive.

## Required Unit Stats

Every unit should use the following core stats. Keep displayed values simple and use the same units everywhere.

| Stat | Description |
|---|---|
| Name | Player-facing name |
| Cost | Resources required to purchase the unit or squad |
| Squad Size | Number of individual models created by one purchase |
| Role Tags | One or more strategic roles |
| Target Layer | Ground, Air, or Both |
| HP | Health per model; a model is destroyed at 0 HP |
| Armor | Flat damage reduced from each incoming hit |
| Shield HP | Optional extra health that is depleted before normal HP |
| Move Speed | Movement speed in meters per second |
| Range | Maximum weapon firing distance in meters |
| Damage | Damage dealt by one projectile or hit before mitigation |
| Attack Interval | Seconds between attacks |
| Projectiles per Attack | Number of shots produced each time the unit attacks |
| Damage Pattern | Single Target, Splash, Chain, Line, or Damage over Time |
| Splash Radius | Optional area affected around impact point |
| Target Priority | The rule used to select targets, usually Nearest |
| Footprint | Small, Medium, or Large; affects formation density and blocking |
| Position | Preferred Frontline, Midline, or Backline placement |
| Ability | Optional special effect with a clear cooldown or trigger |
| Technologies | Two to four optional upgrades that improve or change the unit |

## Core Combat Rules

### Damage and armor

Use flat armor for the prototype:

```text
Damage Taken = max(1, Raw Damage - Armor)
```

Examples:

- A 20-damage attack against 5 armor deals 15 damage.
- A 5-damage attack against 5 armor deals 1 damage.
- A 100-damage cannon against 5 armor deals 95 damage.

This creates a natural difference between rapid low-damage weapons and heavy anti-tank weapons.

### Attack rate and DPS

Use attack interval rather than a separate attack-speed stat.

```text
Single-Target DPS = (Damage × Projectiles per Attack) / Attack Interval
```

DPS is useful as an internal balancing reference, but should not be the only measure of power. Range, target type, splash, armor, movement, and targeting behavior matter just as much.

### Targeting

For the first playable version, use these simple rules:

- Units attack the nearest valid target in range.
- A unit may only target the layers listed on its weapon.
- When its target dies or becomes invalid, it selects a new nearest valid target.
- Units move toward a valid target if none is in range.
- Ranged units stop moving when a valid target is within their maximum range.

Later versions can add priorities such as highest HP, backline, or support targeting. Do not add these until basic battles are readable.

### Squad behavior

- Each model has its own HP and is removed when destroyed.
- A squad continues fighting as long as at least one model remains.
- Each living model contributes its own weapon damage.
- Splash damage can hit multiple models.
- A large single unit has one HP pool and is less vulnerable to splash, but is easier to focus with single-target damage.

## Damage Patterns

Use only these five patterns in the initial prototype.

| Pattern | Behavior | Main use |
|---|---|---|
| Single Target | Damages one target | Anti-tank, general damage, dueling |
| Splash | Damages units in a radius around impact | Chaff clear and formation punishment |
| Chain | Jumps to nearby additional targets | Chaff clear without large explosions |
| Line | Damages targets along a path | Punishes tightly packed formations |
| Damage over Time | Applies damage over a duration | Zone control and anti-healing hooks for later |

## Initial Status Effects

Start with only a small set of status effects.

| Effect | Behavior | Notes |
|---|---|---|
| Shield | Extra HP that is damaged before normal HP | Can be given by a unit or support ability |
| Slow | Reduces move speed by a percentage for a duration | Minimum move speed should remain above zero |
| Stun | Prevents movement and attacking for a short duration | Use short durations; avoid repeat-locking units |
| EMP | Disables abilities and shields for a short duration | Keep the exact disabled systems explicit |
| Heal | Restores HP, up to maximum HP | Do not include resurrection in the first prototype |
| Damage Buff | Increases damage by a percentage for a duration | Limit stacking rules clearly |

Avoid stealth, evasion, critical hits, displacement, resurrection, permanent debuffs, and complex damage resistances in the first prototype.

## Technology Upgrades

Each unit should have **two to four** technologies. A technology may increase a stat or change the unit's role, but role-changing upgrades should be more interesting.

Good prototype upgrade types:

- +HP or +Armor for a tank.
- +Range for artillery or backline damage.
- +Splash Radius for chaff clear.
- Armor penetration for anti-tank units.
- Anti-Air targeting for a ground-only unit.
- Shield ability for a support or tank.
- Slow effect for a control unit.
- Extra projectiles for a missile or shotgun unit.

Example technology design:

| Unit | Technology | Effect | Role impact |
|---|---|---|---|
| Heavy Cannon | Armor-Piercing Rounds | Ignores 50% of armor | Stronger Anti-Tank role |
| Heavy Cannon | Cluster Shells | Small splash radius, lower single-target damage | Gains Chaff Clear role |
| Shield Support | Emergency Barrier | Grants a temporary area shield | Stronger Support role |
| Fast Raider | Anti-Air Missiles | Can target air units | Adds Anti-Air role |

Do not let one unit obtain every answer through technologies. An upgrade should create a choice and a tradeoff, not erase the unit's weaknesses.

## Initial Unit Roster

Build the first prototype with eight to nine units. This is enough to test counterplay without creating an unreadable roster.

| Unit | Primary role | Secondary role | Target layer | Purpose |
|---|---|---|---|---|
| Scout Swarm | Chaff / Screen | Flanker | Ground | Cheap bodies that absorb shots and pressure exposed units |
| Shield Guard | Tank / Anchor | Support | Ground | Durable frontline unit that protects nearby allies with a small shield |
| Auto Cannon | Chaff Clear | Midline DPS | Ground | Rapid splash or multi-shot weapon for clearing swarms |
| Railgun | Anti-Tank | Carry | Ground | Expensive long-range single-target damage with low efficiency against chaff |
| Field Support | Support | Control | Ground | Shields or heals allies; can later gain a slow or EMP upgrade |
| Artillery Platform | Siege | Chaff Clear | Ground | Long-range delayed splash damage; vulnerable to divers |
| Fast Raider | Flanker / Diver | Carry | Ground | Fast backline threat with low durability |
| Interceptor | Anti-Air | Chaff Clear | Air and Ground | Fast aerial defender that intercepts aircraft and clears light targets, but is inefficient against tanks |
| Sky Bomber | Siege | Chaff Clear | Ground | Slow flying artillery that bombs dense ground formations; vulnerable to Interceptors |

## Example Unit Templates

These numbers are placeholders for internal testing. Adjust them based on battle results, not only on calculated DPS.

### Scout Swarm

```text
Cost: 50
Squad Size: 12
Roles: Chaff / Screen, Flanker
Targets: Ground
HP: 60 per model
Armor: 0
Move Speed: 14 m/s
Range: 8 m
Damage: 8
Attack Interval: 0.8 sec
Projectiles per Attack: 1
Damage Pattern: Single Target
Target Priority: Nearest
Footprint: Small
Preferred Position: Frontline

Technologies:
- Reinforced Frames: +30 HP
- Adrenal Drive: +25% move speed
```

### Shield Guard

```text
Cost: 150
Squad Size: 1
Roles: Tank / Anchor, Support
Targets: Ground
HP: 2,000
Armor: 20
Shield HP: 500
Move Speed: 5 m/s
Range: 12 m
Damage: 50
Attack Interval: 1.5 sec
Projectiles per Attack: 1
Damage Pattern: Single Target
Target Priority: Nearest
Footprint: Large
Preferred Position: Frontline

Ability: Every 12 seconds, grant nearby allies a 300 HP shield for 5 seconds.

Technologies:
- Reinforced Plating: +15 Armor
- Wide Barrier: Shield ability affects a larger area
- Taunt Pulse: Nearby enemies prefer targeting this unit for 3 seconds
```

### Auto Cannon

```text
Cost: 150
Squad Size: 2
Roles: Chaff Clear, Midline DPS
Targets: Ground
HP: 450 per model
Armor: 5
Move Speed: 7 m/s
Range: 50 m
Damage: 22
Attack Interval: 0.25 sec
Projectiles per Attack: 2
Damage Pattern: Splash
Splash Radius: 2.5 m
Target Priority: Nearest
Footprint: Medium
Preferred Position: Midline

Technologies:
- High-Explosive Rounds: +1.5 m splash radius
- Extended Feed: +25% attack rate
- Stabilized Mount: +15 m range
```

### Railgun

```text
Cost: 250
Squad Size: 1
Roles: Anti-Tank, Carry
Targets: Ground
HP: 750
Armor: 5
Move Speed: 6 m/s
Range: 90 m
Damage: 600
Attack Interval: 3.0 sec
Projectiles per Attack: 1
Damage Pattern: Single Target
Target Priority: Highest HP within range
Footprint: Medium
Preferred Position: Backline

Technologies:
- Armor-Piercing Slug: Ignore 50% of armor
- Capacitor Bank: -0.5 sec attack interval
- Anti-Air Targeting: May target Air units
```

### Field Support

```text
Cost: 200
Squad Size: 1
Roles: Support, Control
Targets: Ground
HP: 700
Armor: 5
Move Speed: 6 m/s
Range: 35 m
Damage: 15
Attack Interval: 1.0 sec
Projectiles per Attack: 1
Damage Pattern: Single Target
Target Priority: Nearest
Footprint: Medium
Preferred Position: Backline

Ability: Every 8 seconds, heal the most damaged nearby ally for 250 HP.

Technologies:
- Stronger Repairs: Heal +150 HP
- Emergency Shield: Healed target also receives 200 shield HP
- EMP Pulse: Every 15 seconds, disable enemy shields and abilities in a small area for 2 seconds
```

### Artillery Platform

```text
Cost: 300
Squad Size: 1
Roles: Siege, Chaff Clear
Targets: Ground
HP: 900
Armor: 10
Move Speed: 3 m/s
Range: 130 m
Damage: 350
Attack Interval: 4.0 sec
Projectiles per Attack: 1
Damage Pattern: Splash
Splash Radius: 8 m
Target Priority: Highest number of enemies in blast area
Footprint: Large
Preferred Position: Backline

Special Rule: Shell lands 1.0 second after firing.

Technologies:
- Larger Payload: +3 m splash radius
- Long Barrel: +25 m range
- Incendiary Shells: Applies 25 damage per second for 4 seconds
```

### Fast Raider

```text
Cost: 175
Squad Size: 3
Roles: Flanker / Diver, Carry
Targets: Ground
HP: 260 per model
Armor: 0
Move Speed: 18 m/s
Range: 10 m
Damage: 75
Attack Interval: 0.7 sec
Projectiles per Attack: 1
Damage Pattern: Single Target
Target Priority: Backline target when possible; otherwise nearest
Footprint: Small
Preferred Position: Flank

Technologies:
- Burst Thrusters: +30% move speed for the first 6 seconds
- Backline Hunter: Prioritizes support and artillery targets
- Disruptor Blades: Attacks apply 20% slow for 2 seconds
```

### Interceptor

```text
Cost: 200
Squad Size: 4
Roles: Anti-Air, Chaff Clear
Targets: Air and Ground
HP: 230 per model
Armor: 0
Move Speed: 20 m/s
Range: 55 m
Damage: 32
Attack Interval: 0.45 sec
Projectiles per Attack: 2
Damage Pattern: Single Target
Target Priority: Nearest Air target; otherwise nearest Ground target
Footprint: Small
Preferred Position: Midline

Special Rule: Flying unit. Ignores ground-unit collision and can move over ground formations.

Technologies:
- Tracking Missiles: +20 m range against Air targets
- Flak Warheads: Attacks gain 2 m splash radius against Air targets
- Reinforced Airframe: +80 HP per model
```

### Sky Bomber

```text
Cost: 275
Squad Size: 1
Roles: Siege, Chaff Clear
Targets: Ground
HP: 1,050
Armor: 5
Move Speed: 9 m/s
Range: 85 m
Damage: 300
Attack Interval: 3.5 sec
Projectiles per Attack: 1
Damage Pattern: Splash
Splash Radius: 7 m
Target Priority: Largest group of Ground targets within range
Footprint: Large
Preferred Position: Backline

Special Rule: Flying unit. Bomb lands 0.8 seconds after release. Cannot target Air units.

Technologies:
- Heavy Bomb Load: +150 damage and +1.5 sec attack interval
- Incendiary Payload: Bomb applies 20 damage per second for 5 seconds
- Defensive Turret: Can attack Air units within 35 m for low damage
```

## Balance Targets

Use these questions after every prototype test:

- Does every unit have a job that players can describe in one sentence?
- Does each expensive unit have at least one affordable counter?
- Can chaff delay expensive attacks without becoming the best damage option?
- Does splash clear chaff efficiently without also being best against tanks?
- Can fast units reach artillery and support, but still be stopped by defensive positioning?
- Can a player understand target selection and movement from the battle alone?
- Does every technology either strengthen a role or create a new role with a tradeoff?

## Prototype Scope Limits

Do not include these features until the basic roster is fun and balanced:

- Random critical hits.
- High-evasion systems.
- Multiple altitude layers.
- Complex terrain bonuses.
- Large resistance matrices.
- Permanent crowd control.
- Resurrection.
- Inventory items.
- Multiple resource types.
- Deep veterancy systems.
- More than nine initial units.

## Success Criteria

The initial prototype is successful when:

1. Players can identify the roles of units after one or two battles.
2. Players can respond to a visible problem by changing units, technologies, or positioning.
3. Battles produce understandable outcomes rather than unexplained stat checks.
4. No single unit is the correct answer to chaff, tanks, air, backline units, and siege at the same time.
5. The roster creates at least a few viable army compositions and counter-compositions.
