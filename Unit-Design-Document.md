Defines unit stats, deployment, combat behavior, status effects, and technology upgrades for a round-based strategy autobattler.

## Strategic Roles

Roles describe what a unit does in combat. A unit has one primary role and can have secondary roles.

| Role | Purpose | Typical traits | Common counter |
|---|---|---|---|
| Chaff / Screen | Absorb enemy shots and buy time for valuable units | Cheap, numerous, low HP, low damage | Splash damage and rapid multi-target attacks |
| Tank / Anchor | Hold the frontline and absorb concentrated damage | High HP, armor, shields, large body | Anti-tank damage, armor penetration, sustained focus fire |
| Chaff Clear | Efficiently kill numerous low-HP units | Splash, chain attacks, multiple projectiles, fast attacks | Durable targets, spread formations, long-range fire |
| Anti-Tank | Kill armored, shielded, or expensive units | High single-target damage, armor penetration, slow attacks | Chaff, flanking, disruption |
| Carry | Become a high-impact win condition with investment | Expensive, high damage or strong scaling, needs protection | Focus fire, flanking, siege, disruption |
| Support | Improve allies rather than dealing most of the damage | Shields, healing, buffs, targeting help | Flankers, artillery, EMP or disable effects |
| Control | Disrupt enemy movement, targeting, or abilities | Slow, stun, EMP, taunt, mines, zones | Range, removing the controller, later cleanse or immunity effects |
| Siege | Pressure distant or protected targets | Long range, artillery, delayed blasts, area damage | Fast divers, spread formations, flanking |
| Flanker / Diver | Reach vulnerable backline targets | High speed, alternate deployment, burst damage | Defensive screens, short-range defenders, mines |

## Combat Layers

Weapons can target two layers:

- **Ground:** Standard walking or tracked units.
- **Air:** Flying units.

Each weapon specifies whether it can target Ground, Air, or Both.

## Required Unit Stats

Each unit uses the following fields. Distances are in meters and time is in seconds.

| Stat | Description |
|---|---|
| Name | Player-facing name |
| Cost | Resources required to purchase the unit or squad |
| Squad Size | Number of individual models created by one purchase |
| Role Tags | One or more strategic roles |
| Target Layer | Ground, Air, or Both |
| Placement Footprint | Grid cells reserved during initial deployment |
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
| Position | Preferred Frontline, Midline, Backline, or Flank placement |
| Ability | Optional special effect with a clear cooldown or trigger |
| Technologies | Two to four optional upgrades that improve or change the unit |

## Core Combat Rules

### Damage and armor

Armor subtracts a fixed amount from each hit:

```text
Damage Taken = max(1, Raw Damage - Armor)
```

Examples:

- A 20-damage attack against 5 armor deals 15 damage.
- A 5-damage attack against 5 armor deals 1 damage.
- A 100-damage cannon against 5 armor deals 95 damage.

### Attack rate and DPS

Use attack interval rather than a separate attack-speed stat.

```text
Single-Target DPS = (Damage × Projectiles per Attack) / Attack Interval
```

This formula gives damage per second before armor, shields, and other effects.

### Targeting

Target selection and movement follow these rules:

- Units attack the nearest valid target in range.
- A unit may only target the layers listed on its weapon.
- When its target dies or becomes invalid, it selects a new nearest valid target.
- Units move toward a valid target if none is in range.
- Ranged units stop moving when a valid target is within their maximum range.
- A unit with a special target priority uses that priority only when valid targets exist in range.

### Squad behavior

- Each model has its own HP and is removed when destroyed.
- A squad continues fighting as long as at least one model remains.
- Each living model contributes its own weapon damage.
- Splash damage can hit multiple models.
- A single-model unit has one HP pool.

## Placement Grid

The deployment board uses square grid cells. `Placement Footprint` is the rectangular area reserved when the player places one purchased squad or unit. Units move freely after combat begins; footprint only controls initial placement density and initial formation.

| Footprint | Grid cells used | Intended units |
|---|---:|---|
| 2 × 2 | 4 | Compact small squad or light aircraft squad |
| 3 × 2 | 6 | Ranged light squad or medium skirmisher squad |
| 4 × 2 | 8 | Medium squad, twin-vehicle platform, or compact support unit |
| 5 × 2 | 10 | Large swarm; wide but shallow starting formation |
| 3 × 3 | 9 | Heavy single unit or large artillery platform |
| 4 × 3 | 12 | Wide heavy aircraft or large stationary structure |

Each purchase reserves one footprint. Squad models spawn within that area.

### Orientation

Footprints can be rotated in 90-degree steps during placement. Rectangular footprints swap width and depth when rotated:

- Wide orientation: Models start in more columns and fewer rows.
- Deep orientation: Models start in fewer columns and more rows.

Placement footprints cannot overlap.

## Damage Patterns

Weapons use the following damage patterns.

| Pattern | Behavior | Main use |
|---|---|---|
| Single Target | Damages one target | Anti-tank, general damage, dueling |
| Splash | Damages units in a radius around impact | Chaff clear and formation punishment |
| Chain | Jumps to nearby additional targets | Chaff clear without large explosions |
| Line | Damages targets along a path | Punishes tightly packed formations |
| Damage over Time | Applies damage over a duration | Zone control and later anti-healing hooks |

## Status Effects

Status effects change health, movement, attacks, or abilities.

| Effect | Behavior | Notes |
|---|---|---|
| Shield | Extra HP that is damaged before normal HP | Can be given by a unit or support ability |
| Slow | Reduces move speed by a percentage for a duration | Move speed remains above zero |
| Stun | Prevents movement and attacking for a duration | Duration is defined by the source ability |
| EMP | Disables abilities and shields for a short duration | Keep the exact disabled systems explicit |
| Heal | Restores HP, up to maximum HP | Does not restore destroyed models |
| Damage Buff | Increases damage by a percentage for a duration | Stacking behavior is not specified |

## Technology Upgrades

Each unit has two to four technology upgrades. Upgrades modify stats, targeting, weapons, or abilities.

Upgrade types include:

- +HP or +Armor for a tank.
- +Range for artillery or backline damage.
- +Splash Radius for chaff clear.
- Armor penetration for anti-tank units.
- Anti-Air targeting for a ground-only unit.
- Shield ability for a support or tank.
- Slow effect for a control unit.
- Extra projectiles for a missile or shotgun unit.

## Unit Roster

The roster contains ten units.

| Unit | Cost | Primary role | Secondary role | Target layer | Placement footprint | Purpose |
|---|---:|---|---|---|---|---|
| Scout Swarm | 50 | Chaff / Screen | Flanker | Ground | 5 × 2 | Large, fast melee screen that absorbs enemy fire and pressures exposed positions |
| Rifle Squad | 100 | Chaff / Screen | Anti-Air | Air and Ground | 4 × 2 | Cheap ranged squad that screens, attacks aircraft, and has flexible upgrade paths |
| Auto Cannon | 150 | Chaff Clear | Midline DPS | Ground | 4 × 2 | Twin rapid-fire platform that efficiently clears swarms but struggles into armor |
| Shield Guard | 150 | Tank / Anchor | Support | Ground | 3 × 3 | Durable frontline protector that shields nearby allies |
| Fast Raider | 175 | Flanker / Diver | Carry | Ground | 3 × 2 | Fast close-range strike squad that threatens backline units |
| Interceptor | 200 | Anti-Air | Chaff Clear | Air and Ground | 4 × 2 | Fast aerial defender that prioritizes aircraft and light targets but is inefficient against tanks |
| Field Support | 200 | Support | Control | Ground | 3 × 2 | Heals or shields allies and may gain EMP utility |
| Railgun | 250 | Anti-Tank | Carry | Ground | 2 × 2 | Long-range heavy damage that destroys expensive targets but wastes shots on chaff |
| Sky Bomber | 275 | Siege | Chaff Clear | Ground | 4 × 3 | Flying bomber that pressures dense ground armies and must be answered by anti-air |
| Artillery Platform | 300 | Siege | Chaff Clear | Ground | 3 × 3 | Long-range delayed splash damage that punishes grouped ground formations |

## Unit Definitions

The values below are provisional configuration values.

### Scout Swarm

```text
Cost: 50
Squad Size: 24
Roles: Chaff / Screen, Flanker
Targets: Ground
Placement Footprint: 5 × 2 grid cells
HP: 45 per model
Armor: 0
Move Speed: 15 m/s
Range: 6 m
Damage: 7
Attack Interval: 0.7 sec
Projectiles per Attack: 1
Damage Pattern: Single Target
Target Priority: Nearest
Preferred Position: Frontline or Flank

Formation: Models spawn in a wide, shallow formation.

Technologies:
- Reinforced Frames: +20 HP per model
- Adrenal Drive: +25% move speed
- Loose Formation: -15 HP per model; +25% spacing between spawned models
```

### Rifle Squad

```text
Cost: 100
Squad Size: 12
Roles: Chaff / Screen, Anti-Air
Targets: Air and Ground
Placement Footprint: 4 × 2 grid cells
HP: 80 per model
Armor: 0
Move Speed: 7 m/s
Range: 60 m
Damage: 13
Attack Interval: 0.65 sec
Projectiles per Attack: 1
Damage Pattern: Single Target
Target Priority: Nearest Air target; otherwise nearest Ground target
Preferred Position: Midline

Special Rule: Can attack both Air and Ground targets, but has low damage against armored units.

Technologies:
- Incendiary Ammunition: Attacks apply 8 damage per second for 3 seconds
- Range Optics: +20 m range
- Reinforced Shields: +35 shield HP per model
- Focus Fire: +35% damage against targets with more than 1,000 maximum HP
```

### Auto Cannon

```text
Cost: 150
Squad Size: 2
Roles: Chaff Clear, Midline DPS
Targets: Ground
Placement Footprint: 4 × 2 grid cells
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
Preferred Position: Midline

Formation: Two vehicles spawn across the footprint. Exact model spacing is not specified.

Technologies:
- High-Explosive Rounds: +1.5 m splash radius
- Extended Feed: -20% attack interval
- Stabilized Mount: +15 m range
```

### Shield Guard

```text
Cost: 150
Squad Size: 1
Roles: Tank / Anchor, Support
Targets: Ground
Placement Footprint: 3 × 3 grid cells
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
Preferred Position: Frontline

Ability: Every 12 seconds, grant nearby allies a 300 HP shield for 5 seconds.

Technologies:
- Reinforced Plating: +15 Armor
- Wide Barrier: Shield ability affects a larger area
- Taunt Pulse: Nearby enemies prefer targeting this unit for 3 seconds
```

### Fast Raider

```text
Cost: 175
Squad Size: 3
Roles: Flanker / Diver, Carry
Targets: Ground
Placement Footprint: 3 × 2 grid cells
HP: 260 per model
Armor: 0
Move Speed: 18 m/s
Range: 10 m
Damage: 75
Attack Interval: 0.7 sec
Projectiles per Attack: 1
Damage Pattern: Single Target
Target Priority: Backline target when possible; otherwise nearest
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
Placement Footprint: 4 × 2 grid cells
HP: 230 per model
Armor: 0
Move Speed: 20 m/s
Range: 55 m
Damage: 32
Attack Interval: 0.45 sec
Projectiles per Attack: 2
Damage Pattern: Single Target
Target Priority: Nearest Air target; otherwise nearest Ground target
Preferred Position: Midline

Special Rule: Flying unit. Ignores ground-unit collision and can move over ground formations.

Technologies:
- Tracking Missiles: +20 m range against Air targets
- Flak Warheads: Attacks gain 2 m splash radius against Air targets
- Reinforced Airframe: +80 HP per model
```

### Field Support

```text
Cost: 200
Squad Size: 1
Roles: Support, Control
Targets: Ground
Placement Footprint: 3 × 2 grid cells
HP: 700
Armor: 5
Move Speed: 6 m/s
Range: 35 m
Damage: 15
Attack Interval: 1.0 sec
Projectiles per Attack: 1
Damage Pattern: Single Target
Target Priority: Nearest
Preferred Position: Backline

Ability: Every 8 seconds, heal the most damaged nearby ally for 250 HP.

Technologies:
- Stronger Repairs: Heal +150 HP
- Emergency Shield: Healed target also receives 200 shield HP
- EMP Pulse: Every 15 seconds, disable enemy shields and abilities in a small area for 2 seconds
```

### Railgun

```text
Cost: 250
Squad Size: 1
Roles: Anti-Tank, Carry
Targets: Ground
Placement Footprint: 2 × 2 grid cells
HP: 750
Armor: 5
Move Speed: 6 m/s
Range: 90 m
Damage: 600
Attack Interval: 3.0 sec
Projectiles per Attack: 1
Damage Pattern: Single Target
Target Priority: Highest HP within range
Preferred Position: Backline

Technologies:
- Armor-Piercing Slug: Ignore 50% of armor
- Capacitor Bank: -0.5 sec attack interval
- Anti-Air Targeting: May target Air units
```

### Sky Bomber

```text
Cost: 275
Squad Size: 1
Roles: Siege, Chaff Clear
Targets: Ground
Placement Footprint: 4 × 3 grid cells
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
Preferred Position: Backline

Special Rule: Flying unit. Bomb lands 0.8 seconds after release. Cannot target Air units.

Technologies:
- Heavy Bomb Load: +150 damage and +1.5 sec attack interval
- Incendiary Payload: Bomb applies 20 damage per second for 5 seconds
- Defensive Turret: Can attack Air units within 35 m for low damage
```

### Artillery Platform

```text
Cost: 300
Squad Size: 1
Roles: Siege, Chaff Clear
Targets: Ground
Placement Footprint: 3 × 3 grid cells
HP: 900
Armor: 10
Move Speed: 3 m/s
Range: 130 m
Damage: 350
Attack Interval: 4.0 sec
Projectiles per Attack: 1
Damage Pattern: Splash
Splash Radius: 8 m
Target Priority: Largest group of Ground targets within range
Preferred Position: Backline

Special Rule: Shell lands 1.0 second after firing.

Technologies:
- Larger Payload: +3 m splash radius
- Long Barrel: +25 m range
- Incendiary Shells: Applies 25 damage per second for 4 seconds
```
