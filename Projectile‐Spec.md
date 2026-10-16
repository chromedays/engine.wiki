태그: **[기본]** 원래 설계, **[결정]** [구현 결정](Implementation%E2%80%90Decisions)에서 정한 것(2026-10-15).

모든 투사체는 자기 모델의 히트박스 중심(`position`에서 `height_m / 2` 위, 공중 모델은 `altitude_m` 포함)에서 발사된다([D-06](Implementation%E2%80%90Decisions#d-06-충돌-형상과-히트박스)).

## 1. 이동 방정식

### 1.1 비유도 직선탄 (U02, U03, U04, U05, U07, U08)

**[결정]** 직선탄은 매 틱 자기 대상을 다시 조준하고, 조준점을 향해 직선으로 움직인다([D-22](Implementation%E2%80%90Decisions#d-22-직사-명중-판정)):

```text
aim = predict_intercept_position(p, p.target)  if target_leading     # §2.1 계약, 등속
      p.target.hitbox_center                   otherwise
v   = normalize(aim - p.position) * initial_speed_mps
p'  = p + v * dt
```

이 유닛들은 모두 `forward_acceleration_mps2 = 0`이고 `max_speed_mps`가 비어 있다. 속도는 일정한 `initial_speed_mps`다. 모든 직선탄은 가장 빠른 유닛(20 m/s)보다 4배 이상 빠르므로, 다시 조준하면 소멸 한도 안에 언제나 살아 있는 대상에 닿는다([§5.3](#53-직사-탄-판정)).

### 1.2 유도탄 (U06)

방향과 속도는 따로 갱신한다. 조향은 방향을 바꾸고([§2](#2-유도-생명주기)), 전진 가속은 속도를 바꾼다.

```text
speed(t+dt) = min(speed(t) + forward_acceleration_mps2 * dt, max_speed_mps)
heading     = 현재 비행 방향 (§2의 유도 갱신만 바꿈)
v          = heading * speed(t+dt)
p'         = p + v * dt
```

초기 상태: `v0 = launch_direction * initial_speed_mps`. 유도가 꺼져 있으면(`guidance_delay_s` 전이나 대상을 잃은 뒤) 방향은 그대로이고 속도 갱신만 적용된다.

### 1.3 적분

**[결정]** 30 Hz 고정 틱, `dt = 1/30 s`, 하위 스텝 없음([D-01](Implementation%E2%80%90Decisions#d-01-시뮬레이션-타임스텝)). 위 방정식은 틱마다 한 번 계산한다.

`dt`가 고정되면 한 스텝의 투사체 변위 오차는 O(dt²)다. 가장 빠른 탄(U08, 400 m/s)은 틱마다 13.3 m를 움직이므로, 충돌 질의는 반드시 스텝 전체 `p → p'`를 스윕해야 한다([§4](#4-충돌)). 스크립트 궤적은 충돌 질의를 하지 않으므로([D-14](Implementation%E2%80%90Decisions#d-14-스크립트-궤적의-충돌-규칙)) 하위 스텝 샘플링이 필요 없다.

## 2. 유도 생명주기

`GuidedProjectile`(U06)에만 적용한다. 유도하지 않는 무기는 이 상태 기계를 실행하지 않는다.

```text
[ProjectileInstance마다의 상태 기계]
PendingGuidance --지연 끝남--> Steering --대상 잃음 OR 파괴--> Terminal (직진, 조향 없음)
                    |                |
                    |                +--> 유도 시간 끝남 --> Terminal
                    +--> (수명 또는 비행 거리 한도 끝남) --> Expired
```

`Terminal`에 들어가면 조향하지 않는 상태가 **고정**된다. `retargeting_allowed = false`이므로 대상이 다시 나타나도 조향을 다시 시작하지 않는다.

```text
update_guidance(p, dt):                         # 선회 속도 제한 조향 [결정]
    if p.state == Terminal: return              # 고정됨; 조향은 다시 시작하지 않음
    if p.age < guidance_delay_s: return         # 지연 전: 발사 방향으로 비행
    if p.current_target == null or not p.current_target.alive:
        p.state = Terminal                       # 고정; 현재 방향으로 계속
        return
    # PredictiveInterception (CSV guidance_mode):
    intercept = predict_intercept_position(p, p.current_target)
    desired   = normalize(intercept - p.position)
    current   = normalize(p.velocity)
    max_turn  = turn_rate_deg_s * (π / 180) * dt
    new_dir   = rotate_toward(current, desired, max_turn)
    p.velocity = new_dir * p.speed               # 방향 갱신; 속도는 §1.2에서
```

- **[결정]** 조향에는 선회 속도 제한이 있다. 방향은 원하는 방향 쪽으로 초당 최대 `turn_rate_deg_s`만큼 돈다. 속도는 `forward_acceleration_mps2` / `max_speed_mps`로 따로 정한다.
- `retargeting_allowed = false`: 대상을 잃은 뒤 투사체는 현재 방향으로 계속 간다.
- `target_loss_behavior = ContinueStraight`: 대상이 죽으면 더 조향하지 않는다.
- **[결정]** 유도 미사일은 자기 대상과만 충돌한다([D-22](Implementation%E2%80%90Decisions#d-22-직사-명중-판정)). 대상을 잃었거나 충분히 급하게 돌지 못해 닿지 못하면, 소멸할 때까지 아무 해 없이 날아간다.

**유도 시간**은 CSV 열이 아니라 사양이 정하는 규칙이다. 조향은 `guidance_delay_s`부터 투사체가 소멸하거나(수명 또는 비행 거리 한도) 대상을 잃을 때까지, 둘 중 먼저 오는 때까지 켜져 있다. 어떤 필드가 사양 상수이고 어떤 필드가 CSV 열인지는 데이터 사전을 본다.

### 2.1 예측 요격

`guidance_mode = PredictiveInterception`은 계약이 하나인 함수 하나를 정한다:

```text
predict_intercept_position(projectile, target) -> 월드 공간 위치

desired_heading = normalize(intercept_position - projectile.position)
```

예측은 투사체의 **현재** 속도, 가속, 속도 상한(Interceptor는 비행 중에 가속하므로 발사 때의 값이 아님)과 대상의 현재 위치, 속도를 읽는다. 예측 방법(반복 개선, 닫힌 근사, 한 번의 추정)은 구현이 정한다. [§2](#2-유도-생명주기)의 선회 속도 제한이 있으므로 예측이 얼마나 정확하든 조향은 물리적으로 타당하다. 요격 계산은 충돌 검사가 아니라 **조향 결정**이다. 투사체는 여전히 자기 대상에 실제로 닿아 충돌해야 한다([§4](#4-충돌)). `target_leading = true`인 직선탄도 같은 계약을 등속으로 쓴다([§1.1](#11-비유도-직선탄-u02-u03-u04-u05-u07-u08)).

### 2.2 Interceptor 비행 값 (해석적 확인)

CSV에서 온 참고 값(합격 기준이 아니며, 충돌 동작은 따로다):

- 초기 속도 50 m/s, 전진 가속 100 m/s², 최대 속도 120 m/s, 선회 속도 240°/s.
- 비행 거리 한도 200 m: 미사일은 약 t = 1.87초에 200 m를 날아, 2.5초 수명보다 먼저 비행 거리 한도로 소멸한다.

```text
distance(t) = ∫₀ᵗ v(τ) dτ, v(τ) = min(50 + 100τ, 120)
distance(t) = 200을 풀면  →  t ≈ 1.87초
```

- 55 m 떨어져 20 m/s로 곧장 멀어지는 대상: 요격 해 `distance(t) = 55 + 20t`는 t ≈ 0.79초, 비행 거리 ≈ 71 m. 해석적 확인일 뿐이며 선회와 충돌은 모델링하지 않았다.

## 3. 스크립트 궤적 (U09 Sky Bomber, U10 Artillery Platform)

**[결정]** 궤적은 중력 시뮬레이션이 아니라 저작한 곡선이다(`gravity_scale = 0`). 끝점은 발사할 때 고정되고, 투사체는 그곳에 도착했을 때만 기폭한다([§5.2](#52-기폭-규칙-공성-궤적), [D-14](Implementation%E2%80%90Decisions#d-14-스크립트-궤적의-충돌-규칙)).

```text
C(u)  = LaunchPoint + u*(ImpactPoint - LaunchPoint) + 4*h*u*(1-u)*WorldUp
C'(u) = (ImpactPoint - LaunchPoint) + 4*h*(1-2u)*WorldUp
0 <= u <= 1
```

- `LaunchPoint`는 발사한 모델의 히트박스 중심이며, 공중 유닛은 고도를 포함한다(U09 Sky Bomber: 10 m + 0.75 m = 10.75 m, [D-08](Implementation%E2%80%90Decisions#d-08-공중-고도)).
- `ImpactPoint`는 발사 순간 대상의 지면 위치다. 그 뒤에 대상이 움직이거나 죽어도 갱신해서는 안 된다.
- `h`는 `arc_height_m`이다.
- 실행 중 속도는 설정된 속력으로 정규화한 `C'(u)`다. 투사체는 `u`를 일정하게 늘리는 것이 아니라 **누적 호 길이**로 나아간다.

### 3.1 호 길이 전진

`C'(u)`는 `u`에 대해 아핀이므로 `|C'(u)|`는 이차식의 제곱근이고, 호 길이는 **해석적으로** 적분할 수 있다(`asinh` 등이 들어간 닫힌 해). 구현은 닫힌 해와 수치 적분 중 어느 것을 써도 되며, 둘 다 맞다. 참조 구현: 수치 적분으로 조회 표(LUT)를 만들고 역변환에 보간을 쓴다.

```text
arc_length(u) = ∫₀ᵘ |C'(t)| dt
u(t+dt)      = arc_length⁻¹(arc_length(u) + speed * dt)
```

**[결정]** 참조 방법([D-11](Implementation%E2%80%90Decisions#d-11-호-길이-lut-정확도)): 발사할 때 `arc_length(u)`의 64구간 표를 만든다. 각 구간에는 Simpson 공식을 쓴다. 역변환은 이진 탐색과 선형 보간으로 한다. 남은 호 길이가 `speed × dt` 이하가 되면 마지막 스텝은 `ImpactPoint`에 맞춘다. 현재 로스터가 쏠 수 있는 모든 궤적에서 측정하면 위치 오차는 1 cm 미만이고, 정수 틱 단위 비행 시간은 정확한 호 길이와 같다. 구현은 닫힌 해를 대신 써도 된다.

### 3.2 경로 길이 상한

이 곡선의 경로 길이는 `chord + 2*h`를 넘지 않는다:

```text
L = |ImpactPoint - LaunchPoint| + 2*h
```

소멸 여유 확인:

| 유닛 | 최대 현 길이 | 궤적 높이 | L (상한) | 해당 속력의 비행 시간 | 최대 사거리의 실제 경로 | 수명 | 비행 거리 한도 | 통과 |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| U09 | 85.7 m (지면 사거리 85 m, 10.75 m에서 발사) | 20 m | 125.7 m | 2.79초 @ 45 m/s | 96.8 m (2.15초) | 5.0초 | 200 m | 예 |
| U10 | 130.0 m (지면 사거리 130 m, 1.5 m에서 발사) | 30 m | 190.0 m | 3.45초 @ 55 m/s | 146.6 m (2.67초) | 6.0초 | 260 m | 예 |

## 4. 충돌

**[결정]** 모델 히트박스는 세로 원기둥이다. 반지름은 `radius_m`, 높이는 `height_m`이고, 바닥은 지상 모델이면 지면, 공중 모델이면 `altitude_m`이다([D-06](Implementation%E2%80%90Decisions#d-06-충돌-형상과-히트박스)). 직사 투사체(`Straight`와 `GuidedProjectile`)는 자기 대상만 검사한다([D-22](Implementation%E2%80%90Decisions#d-22-직사-명중-판정)):

```text
query_hit(p, start: Vector3, end: Vector3) -> hit(t) | miss
    # 반지름 collision_radius_m인 구를 start → end로 스윕해
    # p.target의 원기둥에 대해서만 검사; t in [0, 1]은 스텝에서 처음 닿는 지점
```

구현은 다음을 반드시 지켜야 한다:

- 질의는 끝점 겹침만 보는 것이 아니라 스텝 전체 `start → end`에 대한 **스윕** 검사다. U08(틱당 13.3 m)에는 필수다.
- 투사체의 자기 대상만 맞을 수 있다. 아군이든 적이든 다른 모델은 탄을 막지도, 맞지도 않으며, 아군 피해도 없다([D-09](Implementation%E2%80%90Decisions#d-09-아군-피해)).
- **[결정]** 직접 대상은 언제나 기폭 집합에 포함된다([전투 규칙 §7](Combat%E2%80%90Rules#7-범위-피해)). 그래서 충돌을 범위 피해 필터와 따로 알릴 필요가 없다.
- `ScriptedArc` 투사체는 충돌 질의를 하지 않고 끝점에서 기폭한다([§5.2](#52-기폭-규칙-공성-궤적)).
- 근접 공격은 이 인터페이스를 아예 거치지 않는다(투사체가 생기지 않음).

## 5. 소멸과 기폭

투사체마다:

```text
age              = 생성된 뒤 지난 초
distance_traveled = ∫ |v| dt
expired = (age >= lifetime_s)
         OR (distance_traveled >= max_travel_m)  max_travel_m이 있을 때
```

- **[결정]** `lifetime_s`와 `max_travel_m`이 둘 다 있으면 먼저 닿는 쪽에서 소멸한다. 우선순위는 없고 둘 다 검사한다.
- **[결정]** 맞기 전에 대상이 죽거나 유효한 대상이 아니게 된 직사 투사체는 피해도 범위 피해도 없이 즉시 사라진다. 그 탄은 버려진다([D-22](Implementation%E2%80%90Decisions#d-22-직사-명중-판정)). 유도 미사일은 대신 `target_loss_behavior`를 따라, 소멸할 때까지 아무 해 없이 날아간다([§2](#2-유도-생명주기)).
- **[기본]** 근접에는 투사체가 없으므로 소멸도 없다.

### 5.1 스텝 안의 소멸 경계

**[결정]** 구현은 투사체를 소멸 경계를 넘어 한 타임스텝 통째로 전진시킨 뒤, 소멸 뒤에 일어난 충돌을 인정해서는 안 된다. 전진은 가장 이른 시간 경계로 제한하며, 모든 항은 **시간 길이**다:

```text
permitted_dt = min(
    requested_dt,
    lifetime_s - age,
    time_to_remaining_travel_budget(projectile),   # 가속과 속도 상한을 포함한 이동 적분기 사용
    time_to_arc_endpoint(projectile)               # ScriptedArc만; 남은 호 길이 / 일정 속력; 그 밖에는 +inf
)
```

`time_to_remaining_travel_budget`는 반드시 선택한 이동 적분기(전진 가속과 속도 상한 포함)로 계산해야 한다. 남은 거리를 현재 속력으로 나누는 것은 등속 이동에서만 맞으며, 가속하는 투사체가 예산을 넘어 날아가게 할 수 있다. 그다음 허용된 경로 구간에서만 충돌을 질의한다:

- 스크립트 궤적은 충돌 질의를 하지 않는다. 궤적에서 `time_to_arc_endpoint`는 소멸이 아니라 기폭 시점이다([§5.2](#52-기폭-규칙-공성-궤적)).
- 경계 너머에서 일어날 충돌은 인정하지 않으며, 투사체는 소멸한다.
- 시각이 다른 사건은 시간 순서대로 처리한다. **[결정]** 충돌 시각과 소멸 경계 시각이 **같으면** 명중을 인정한다: 명중 시각이 경계와 같거나 그보다 이르면 명중이다([D-16](Implementation%E2%80%90Decisions#d-16-충돌과-소멸이-같은-시각일-때)).

### 5.2 기폭 규칙 (공성 궤적)

**[결정]** `trajectory_mode = ScriptedArc`일 때([D-14](Implementation%E2%80%90Decisions#d-14-스크립트-궤적의-충돌-규칙)):

- 기폭은 **고정된 `ImpactPoint`에 도착했을 때만** 일어난다. 궤적은 지나가는 길의 모든 모델을 무시한다.
- `ImpactPoint`는 대상이 움직이거나 죽어도 갱신하지 않는다. 계속 움직이는 빠른 대상은 폭발을 피할 수 있고, 느리거나 멈춘 대상은 피할 수 없다.
- 이 기폭에는 직접 대상이 없다. 피해자는 범위 피해 규칙만으로 정한다([전투 규칙 §7](Combat%E2%80%90Rules#7-범위-피해)).

### 5.3 직사 탄 판정

**[결정]** `Straight`와 `GuidedProjectile`에 대해([D-22](Implementation%E2%80%90Decisions#d-22-직사-명중-판정)): 투사체가 자기 대상에 맞으면 [전투 규칙 §7](Combat%E2%80%90Rules#7-범위-피해)에 따라 **기폭 피해자 집합 하나**를 정하고(`splash_radius = 0`이면 대상 하나, `splash_radius > 0`이면 대상과 범위 피해 필터를 통과한 집합), 그다음 **투사체를 없앤다**. 모든 유닛이 `piercing_count = 0`이므로 투사체는 명중한 뒤 계속 가지 않는다. 대상이 먼저 죽거나 소멸 전까지 명중하지 못하면, 투사체는 피해 사건 없이 사라진다.

도달 확인: 직사 무기마다 최대 사거리에서 20 m/s(로스터에서 가장 빠른 이동 속도)로 곧장 달아나는 대상에게 쏜다.

| 유닛 | 사거리 | 탄속 | 명중까지 시간 | 비행 거리 | 비행 거리 한도 | 수명 한도 | 통과 |
|---|---:|---:|---:|---:|---:|---:|---|
| U02 Rifle Squad | 60 m | 180 m/s | 0.38초 | 67.5 m | 90 m | 1.0초 | 예 |
| U03 Auto Cannon | 50 m | 140 m/s | 0.42초 | 58.3 m | 80 m | 1.0초 | 예 |
| U04 Shield Guard | 12 m | 80 m/s | 0.20초 | 16.0 m | 25 m | 0.5초 | 예 |
| U05 Fast Raider | 10 m | 140 m/s | 0.08초 | 11.7 m | 40 m | 0.5초 | 예 |
| U06 Interceptor | 55 m | 50 → 120 m/s | 0.795초 | 70.9 m | 200 m | 2.5초 | 예 |
| U07 Field Support | 35 m | 120 m/s | 0.35초 | 42.0 m | 60 m | 1.0초 | 예 |
| U08 Railgun | 90 m | 400 m/s | 0.24초 | 94.7 m | 130 m | 0.5초 | 예 |

Interceptor 행은 선회를 무시한 [§2.2](#22-interceptor-비행-값-해석적-확인)의 해석적 확인에서 왔다.

## 6. 유닛별 요약표

아래 값은 모두 실행할 때 `unit_stats.csv`에서 복사한다. 하드코딩하지 않는다. 이 표가 CSV와 다르면 CSV가 이긴다.

| 유닛 | attack_type | initial_speed_mps | forward_accel_mps² | max_speed_mps | lifetime_s | max_travel_m | collision_radius_m | turn_rate_deg_s | trajectory_mode | arc_height_m | target_leading |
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

Interceptor에만 있는 추가 필드(CSV에서):

```text
guidance_delay_s: 0.05
guidance_mode: PredictiveInterception
retargeting_allowed: false
target_loss_behavior: ContinueStraight
```

## 7. CSV 데이터 사전

`unit_stats.csv`가 수치 설정의 기준이다. 규칙:

- **빈 값:** 빈칸은 그 필드가 그 유닛의 공격 방식에 해당하지 않는다는 뜻이다. 단, 아래에서 공통 기본값을 명시한 필드는 예외다. 투사체 기본값은 근접 공격에 적용하지 않는다. 이 규칙 하나를 문서 전체에서 쓰며, [유닛 설계 문서](Unit-Design-Document)도 같은 규칙을 적는다.
- **기본값은 필드마다 따로다.** 아래에 공통 기본값이 명시된 필드만 비었을 때 그 값을 쓰고, 나머지 빈 투사체 필드는 그냥 해당 없음이다.
- **사양이 정하는 상수:** CSV 열이 아예 아닌 필드(Inherited Velocity, Splash Falloff, Guidance Duration)는 이 사양에서 한 번 정의한 대로 적용한다. 빈 CSV 칸이 아니다.
- **`target_leading`:** 불리언 `true`/`false`. 직선탄에서 `true`는 매 틱의 조준점이 예측 요격점이라는 뜻이고, `false`는 대상의 히트박스 중심이라는 뜻이다([§1.1](#11-비유도-직선탄-u02-u03-u04-u05-u07-u08)). 유도탄에서 `true`는 발사할 때의 예측 조준을 뜻하며, 비행 중 유도는 유도 열과 유도 시간 규칙이 정한다. 공성 궤적(`false`)은 끝점을 대상의 지면 위치에 고정한다.
- **`target_loss_behavior`:** 유도 전용(`ContinueStraight`). 비유도와 근접은 비워 둔다. 공성 궤적은 규칙에 따라 고정된 끝점을 유지한다.
- **`projectile_hp`:** 모든 투사체에서 비어 있다. 요격용 HP는 없다.
- 불리언 필드는 `true`/`false` 문자열이다. 열거형 필드는 보이는 그대로 적는다.
- 유도 시간 규칙은 CSV 열이 아니라 이 사양에서 정한다.

### 7.1 공통 기본값 (필드가 비어 있고 그 필드에 기본값이 있을 때 적용)

| 필드 | 비었을 때 기본값 |
|---|---|
| `launch_spread_deg` | 0 |
| `aim_point_scatter_m` | 0 |
| Inherited Velocity (CSV 열 아님) | 0 |
| Gravity Scale | 0 |
| Splash Falloff (CSV 열 아님) | 평탄: 반지름 안은 전부, 밖은 0 |
| `piercing_count` | 0 |
| `interceptable` | false |
| Projectile HP | 쓰지 않음(CSV 열이며 항상 빔) |
| `retargeting_allowed` | 유도 전용: `false` (비유도와 근접에는 기본값 없음) |

### 7.2 열

| 열 | 타입 / 단위 | 설명 |
|---|---|---|
| `unit_id` | 문자열 | 고정 ID, U01–U10 |
| `name` | 문자열 | 표시 이름 |
| `cost` | 정수 | 구매 비용 |
| `squad_size` | 정수 | 구매 한 번당 모델 수 |
| `roles` | 문자열 | 쉼표로 구분한 태그. 메타데이터일 뿐 |
| `unit_layer` | 열거형 | `Ground` 또는 `Air`. 유닛이 차지하는 레이어 |
| `target_layer` | 열거형 | `Ground`, `Air`, `Both`. 무기가 맞힐 수 있는 레이어 |
| `footprint_w`, `footprint_d` | 정수 | 배치 격자 칸 수. [배치와 위치 지정](Deployment%E2%80%90and%E2%80%90Placement) 참고 |
| `radius_m` | 수, m | 히트박스 원기둥 반지름, > 0. 분리 무게(`radius_m²`)와 생성 간격 한도도 정한다([D-06](Implementation%E2%80%90Decisions#d-06-충돌-형상과-히트박스), [D-07](Implementation%E2%80%90Decisions#d-07-분대-생성-간격), [D-19](Implementation%E2%80%90Decisions#d-19-경로-탐색과-모델-간-충돌-회피)) |
| `height_m` | 수, m | 히트박스 원기둥 높이, > 0 |
| `altitude_m` | 수, m, 또는 빈칸 | 히트박스 바닥의 비행 고도. 공중은 필수, 지상은 빈칸([D-08](Implementation%E2%80%90Decisions#d-08-공중-고도)) |
| `hp` | 정수 | 모델당 체력, 피해 단위 |
| `armor` | 정수 | HP에 들어가는 명중마다 빼는 고정 피해, 피해 단위. 명중당 최소 피해 1 |
| `shield_hp` | 정수 또는 빈칸 | HP보다 먼저 공격을 통째로 흡수하는 실드. 실드를 비우는 공격도 HP로 넘치지 않는다([D-05](Implementation%E2%80%90Decisions#d-05-실드와-방어력의-상호작용)). 빈칸은 실드 없음 |
| `move_speed` | 수, m/s | 지상 또는 공중 이동 속도 |
| `range` | 수, m | 무기의 최대 발사 거리. 지면 평면에서 중심 사이로 잰다([D-21](Implementation%E2%80%90Decisions#d-21-사거리-측정과-정지-거리)) |
| `damage` | 정수, 피해 단위 | 방어력과 실드 적용 전 명중당 피해 |
| `attack_interval` | 수, 초 | 공격 사이의 시간. 반드시 > 0 |
| `hits_or_shots_per_attack` | 정수 | 예전의 `Projectiles per Attack`을 대신한다. 근접도 같은 필드를 쓴다 |
| `splash_radius` | 수, m | 0은 단일 대상 피해 |
| `attack_type` | 열거형 | `Melee`, `UnguidedProjectile`, `GuidedProjectile` |
| `initial_speed_mps` | 수, m/s | 근접은 빈칸 |
| `forward_acceleration_mps2` | 수, m/s² | 등속 탄은 0, 근접은 빈칸 |
| `max_speed_mps` | 수, m/s | 빈칸은 해당 없음(등속) |
| `lifetime_s` | 수, 초 | 근접은 빈칸 |
| `max_travel_m` | 수, m | 근접은 빈칸. 소멸 규칙 참고 |
| `collision_radius_m` | 수, m | 근접은 빈칸 |
| `gravity_scale` | 수 | 현재 모든 투사체에서 0 |
| `turn_rate_deg_s` | 수, 도/초 | 유도 전용 |
| `guidance_delay_s` | 수, 초 | 유도 전용 |
| `guidance_mode` | 열거형 | `PredictiveInterception`. 유도 전용 |
| `aim_point_scatter_m` | 수, m | 공통 기본값으로 모두 0 |
| `launch_spread_deg` | 수, 도 | 공통 기본값으로 모두 0 |
| `piercing_count` | 정수 | 모두 0 |
| `interceptable` | 불리언 | 모두 `false` |
| `projectile_hp` | 빈칸 | 항상 비어 있는 CSV 열. 요격용 HP는 없다 |
| `trajectory_mode` | 열거형 | `Straight` 또는 `ScriptedArc` |
| `arc_height_m` | 수, m | 공성 유닛 전용 |
| `retargeting_allowed` | 불리언 또는 빈칸 | 적힌 곳은 `false` |
| `target_loss_behavior` | 열거형 | `ContinueStraight`. 유도 전용, 그 밖에는 빈칸 |
| `target_leading` | 불리언 | 위의 설명 참고 |
