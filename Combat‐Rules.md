규칙마다 출처 태그가 붙는다:

- **[기본]** 원래 설계에서 온 것.
- **[결정]** [구현 결정](Implementation%E2%80%90Decisions)에서 정한 것(2026-10-15). 결정 ID를 링크한다.

단위: 거리는 미터, 시간은 초, 피해와 체력은 피해 단위(현재 CSV에서는 정수).

## 1. 레이어와 대상 유효성

무기는 `target_layer`를 `{Ground, Air, Both}` 중 하나로 선언한다. 유닛은 `{Ground, Air}` 중 하나의 `unit_layer`를 차지한다.

```text
is_valid_target(attacker, candidate):
    candidate.alive
    AND candidate.team != attacker.team
    AND (attacker.target_layer == Both OR attacker.target_layer == candidate.unit_layer)
```

- **[기본]** 무기는 자기가 선언하지 않은 레이어의 대상에게 피해를 주어서는 안 된다.
- **[기본]** `Both`는 지상과 공중 대상을 똑같이 다룬다. 레이어는 선택 우선순위가 아니다.
- **[기본]** `roles`의 `Anti-Air`는 메타데이터이며 선택을 바꾸지 않는다.
- **[결정]** 직사, 근접, 범위 피해는 적 모델에게만 들어간다. 아군 피해는 없다([D-09](Implementation%E2%80%90Decisions#d-09-아군-피해)).

## 2. 대상 선택

- **[기본]** 모델은 `range` 안에서 가장 가까운 유효한 대상을 공격한다.
- **[기본]** 대상이 죽거나 무효가 되면 모델은 새로 가장 가까운 유효한 대상을 고른다.
- **[기본]** 사거리 안에 유효한 대상이 없으면 모델은 가장 가까운 유효한 대상 쪽으로 움직인다.
- **[결정]** 교전 중이 아닌 모델은 0.25초(8틱)마다, 그리고 고른 대상이 죽거나 무효가 되면 그 즉시 가장 가까운 유효한 적을 다시 고른다. 고른 대상이 `range` 안에 들어오면 모델은 그 대상과 **교전**하고, 대상이 죽거나, 무효가 되거나, `range`를 벗어날 때까지 그 대상을 유지한다. 그러면 같은 틱에 다시 고른다([D-20](Implementation%E2%80%90Decisions#d-20-대상-유지)).
- **[결정]** 피해 예약은 없다. 여러 모델이 같은 대상과 교전할 수 있고, 대상이 죽을 때 날아가던 탄은 버려진다([D-20](Implementation%E2%80%90Decisions#d-20-대상-유지), [D-22](Implementation%E2%80%90Decisions#d-22-직사-명중-판정)).
- **[결정]** 거리는 지면 평면(x, z)에서 중심 사이로 재며, 고도는 무시한다([D-21](Implementation%E2%80%90Decisions#d-21-사거리-측정과-정지-거리)).
- **[결정]** 거리가 같은 후보 중에서는 생성 슬롯 번호가 작은 쪽이 이긴다([D-03](Implementation%E2%80%90Decisions#d-03-같은-거리-대상의-동률-처리)).

탐색은 거리와 **상관없이** 가장 가까운 유효한 적을 찾는다. 그다음 `range` 비교로 그 적과 교전할지, 그쪽으로 움직일지를 정한다:

```text
TargetCandidate { model: ModelInstance, distance_m: number }

ground_distance(a, b) = sqrt((a.x - b.x)² + (a.z - b.z)²)          # 고도 무시

find_nearest_valid_enemy(model) -> TargetCandidate | null:
    best = null
    for c in enemies, 슬롯 순서로, is_valid_target(model, c)인 것만:   # 사거리로 제한하지 않음
        d = ground_distance(model.position, c.position)
        if best == null or d < best.distance_m: best = TargetCandidate(c, d)   # 엄격한 <: 동률이면 슬롯이 작은 쪽
    return best

update_target(model, tick):                                   # 이동 전, 틱마다 한 번
    t = model.target
    if t != null and not is_valid_target(model, t):
        t = null                                               # 죽었거나 무효가 됨: 지금 다시 고름
    if model.engaged and (t == null or ground_distance(model, t) > model.range):
        model.engaged = false; t = null                        # 놓아줌: 지금 다시 고름
    if not model.engaged and (t == null or tick mod 8 == 0):  # 교전 전: 0.25초마다 다시 고름
        nearest = find_nearest_valid_enemy(model)
        t = nearest.model if nearest != null else null
    model.target = t
    if t != null and ground_distance(model, t) <= model.range:
        model.engaged = true                                   # 죽거나, 무효가 되거나, 사거리를 벗어날 때까지 고정
```

대상이 없는 모델은 제자리에 있는다. 대상은 있지만 교전 중이 아닌 모델은 그 대상 쪽으로 움직인다. 교전 중인 모델은 무기가 준비되면 쏜다([§4](#4-공격-주기)). 같은 계약이 [유닛 설계 문서](Unit-Design-Document#유닛-생명주기)에도 있다.

무기의 `range`는 모델이 대상과 교전하고 발사할 수 있는 최대 지면 평면 거리다. 투사체의 `max_travel_m`과는 별개다.

## 3. 이동

- **[기본]** 사거리 안에 대상이 없으면 유닛은 유효한 대상 쪽으로 움직인다.
- **[결정]** 기본 규칙 "대상이 사거리 안이면 멈춘다"를 다듬는다: 모델은 대상이 `range`의 **90%** 안에 들 때까지 대상 쪽으로 계속 움직인 뒤 멈춘다. 대상이 100% 안에 들어오면 아직 움직이는 중에도 쏠 수 있다([D-21](Implementation%E2%80%90Decisions#d-21-사거리-측정과-정지-거리)).
- **[기본]** `U01 Scout Swarm`(`attack_type = Melee`)은 `range = 6`이고, 대상이 그 사거리 안이면 피해를 준다. 사거리 값이 곧 트리거이며 따로 접촉 검사를 하지 않는다([D-13](Implementation%E2%80%90Decisions#d-13-근접-피해-전달)).
- **[결정]** 경로 탐색은 없다. 움직이는 모델은 대상으로 곧장 다가간다([D-19](Implementation%E2%80%90Decisions#d-19-경로-탐색과-모델-간-충돌-회피)).
- **[결정]** 같은 레이어에서 겹친 모델끼리 `radius_m²` 무게로 서로 밀어내므로, 큰 유닛이 작은 유닛을 밀어낸다. 공중과 지상은 서로 밀지 않고, 모델은 전장 안에 머문다([D-19](Implementation%E2%80%90Decisions#d-19-경로-탐색과-모델-간-충돌-회피)).
- **[결정]** 공중 모델은 자기 `altitude_m`에서 날고, 움직이는 동안 그 고도를 유지한다([D-08](Implementation%E2%80%90Decisions#d-08-공중-고도)).

```text
move(model):
    if model.target == null: return                                    # 제자리
    d    = ground_distance(model, model.target)
    stop = 0.9 * model.range
    if d > stop:
        step = min(move_speed * dt, d - stop)                           # 정지 거리를 넘지 않음
        model.position += normalize_xz(model.target.position - model.position) * step

separate(models):                          # 모든 모델이 움직인 뒤; 밀기를 모아 한 번에 적용
    for 같은 레이어이고 ground_distance(a, b) < a.radius + b.radius인 각 쌍 (a, b):
        overlap = a.radius + b.radius - ground_distance(a, b)
        wa = a.radius²;  wb = b.radius²
        a를 b에게서 overlap * wb / (wa + wb)만큼 밀어냄
        b를 a에게서 overlap * wa / (wa + wb)만큼 밀어냄
    모든 모델을 반지름만큼 안쪽으로 들여 전장 안에 붙잡음
```

정확히 같은 점에 있는 두 모델은 x축으로 갈리고, 슬롯이 작은 쪽이 −x 쪽으로 간다.

이동 속도는 `move_speed`(m/s)다.

## 4. 공격 주기

```text
interval        = attack_interval                         (초, > 0)
attacks_per_s   = 1 / attack_interval
```

- **[기본]** 공격 속도는 오직 `attack_interval`로 정한다. 따로 공격 속도 수치는 없다.
- **[결정]** 라운드가 시작될 때 모든 모델의 쿨다운은 0이므로, 모델은 교전하는 첫 틱에 발사한다([D-02](Implementation%E2%80%90Decisions#d-02-첫-공격-시점)).
- **[결정]** 쿨다운은 움직이는 동안에도, 대상이 없을 때도 매 틱 `dt`씩 줄어든다. 모델이 발사할 때만 `attack_interval`로 초기화되고, 대상이 바뀌어도 초기화되지 않는다([D-04](Implementation%E2%80%90Decisions#d-04-대상이-바뀔-때의-쿨다운)). 30 Hz에서 간격은 그 시간과 같거나 처음 넘는 틱에 끝난다(0.65초 → 20틱)([D-01](Implementation%E2%80%90Decisions#d-01-시뮬레이션-타임스텝)).

진단용 DPS(입력 값이 아니며 CSV에 저장하지 않음):

```text
raw_dps_per_model = damage * hits_or_shots_per_attack / attack_interval
raw_dps_squad     = raw_dps_per_model * squad_size           (모든 모델이 살아서 쏠 때)
```

원시 DPS는 방어력, 실드, 오버킬, 버려진 탄을 반영하기 전의 값이다.

## 5. 일제 사격

- **[기본]** 살아 있는 모델은 저마다 자기 무기로 공격한다.
- **[결정]** 모델 하나의 공격 한 번은 `hits_or_shots_per_attack`발(또는 근접 타격)을 낸다. 그 공격의 모든 탄은 모델이 교전 중인 대상에게 가며, 여러 대상에 나뉘지 않는다. 한 분대의 모델들은 서로 다른 대상과 교전해도 된다.
- **[기본]** `Melee` 공격은 `ProjectileInstance`를 **하나도** 만들지 않는다. 근접 타격 하나하나가 즉시 피해 사건이다.

```text
fire(model):
    t = model.target                          # 교전 중인 대상
    for i in 0 .. hits_or_shots_per_attack - 1:
        if attack_type == Melee:  apply_damage(t, damage)                         # §6
        else:                     spawn Projectile(config, launch_from=model, target=t)
```

## 6. 피해 파이프라인

모델 하나에 대한 모든 피해 사건(직사 명중, 범위 피해, 근접 타격)에 적용하며, 사건이 생기는 결정론적 순서대로 처리한다([D-12](Implementation%E2%80%90Decisions#d-12-결정론)).

```text
apply_damage(model, raw):                              # raw: 감쇠 전 피해, 정수
    if model.shield > 0:                               # [결정] 실드가 공격을 통째로 받음
        model.shield = max(0, model.shield - raw)      # 남는 피해는 버림; 방어력 미적용
        return
    model.pending_hp_damage += max(1, raw - model.armor)   # [기본] 고정 방어력, 명중당 최소 1

end_of_tick(model):                                    # [결정] 죽음은 함께 정해짐
    model.hp = max(0, model.hp - model.pending_hp_damage)
    model.pending_hp_damage = 0
    if model.hp == 0: destroy(model)
```

- **[기본]** 방어력은 명중마다 고정 값을 뺀다. HP에 들어가는 공격은 최소 1의 피해를 준다([D-23](Implementation%E2%80%90Decisions#d-23-방어력-공식)).
- **[기본]** 최소 1 규칙은 명중당 피해에 적용하며, 남은 체력에는 적용하지 않는다.
- **[결정]** 실드 HP가 0보다 큰 모델이 맞은 공격은 실드가 통째로 흡수한다. 공격이 남은 실드보다 크면 실드는 0이 되고 남는 피해는 버려진다. 실드 피격에는 방어력을 적용하지 않는다([D-05](Implementation%E2%80%90Decisions#d-05-실드와-방어력의-상호작용)).
- **[결정]** 실드 HP는 라운드 중에 회복되지 않는다. 모든 모델은 매 라운드 HP와 실드 HP가 가득 찬 채로 시작한다([D-10](Implementation%E2%80%90Decisions#d-10-실드-회복)).
- **[결정]** HP 피해는 틱 동안 더해졌다가 틱 끝에 적용되므로, 한 틱의 죽음은 모두 동시다. HP가 0이 된 모델도 그 틱에 무기가 준비되어 있었다면 이미 발사했다([D-24](Implementation%E2%80%90Decisions#d-24-라운드-종료와-점수)).
- 수치형: CSV의 피해와 HP 값은 모두 정수이고, 위 파이프라인은 정수 연산이다. 이 문서를 고치지 않고 소수 피해를 들여와서는 안 된다.

## 7. 범위 피해

`splash_radius = 0`은 단일 대상 피해다. `splash_radius > 0`이면:

```text
detonate(projectile, impact_point, direct_target_or_null):
    victims = { m in enemy models where
                  weapon.target_layer가 m.unit_layer를 허용
                  AND hitbox_distance(m, impact_point) <= splash_radius }   # 평탄, 경계 포함
    if direct_target != null and direct_target이 레이어 허용 집합에 있음:
        victims.add(direct_target)                                          # 직접 대상은 언제나 한 번 포함
    for m in victims:                                                       # 모델마다 정확히 한 번
        apply_damage(m, damage)

hitbox_distance(m, p):                 # p에서 m의 원기둥 위 가장 가까운 점까지의 3D 거리; 안쪽이면 0
    dr   = max(0, ground_distance(m.position, p) - m.radius)
    base = m.position.y                  # 지상은 0, 공중은 altitude_m
    dy   = max(0, base - p.y, p.y - (base + m.height))
    return sqrt(dr² + dy²)
```

- **[결정]** 감쇠는 평탄하다: 반지름 안의 모든 피해자는 `damage`를 다 받고, 반지름 밖의 모델은 받지 않는다.
- **[결정]** 직접 명중 대상이면서 반지름 안에도 있는 모델은 기폭 한 번에 `apply_damage`를 **정확히 한 번** 받는다. 직접 피해와 범위 피해는 겹치지 않는다.
- **[기본]** 범위 피해는 무기가 노릴 수 있는 레이어에만 들어간다. `Ground` 전용 폭발은 공중 모델에게 피해를 주어서는 안 된다.
- **[결정]** 범위 피해는 아군 모델에게 들어가지 않는다([D-09](Implementation%E2%80%90Decisions#d-09-아군-피해)).
- **[결정]** 거리는 모델의 중심이 아니라 히트박스까지 잰다([D-06](Implementation%E2%80%90Decisions#d-06-충돌-형상과-히트박스)).
- **[결정]** 범위 피해가 있는 직선탄(U03 Auto Cannon)은 자기 대상에서 기폭하며 그 대상이 직접 대상이다. 스크립트 궤적은 고정된 `ImpactPoint`에서 직접 대상 없이 기폭한다([D-14](Implementation%E2%80%90Decisions#d-14-스크립트-궤적의-충돌-규칙)).

## 8. 라운드 종료와 점수

**[결정]** ([D-24](Implementation%E2%80%90Decisions#d-24-라운드-종료와-점수))

```text
라운드 종료:  한쪽에 살아 있는 모델이 없음  OR  tick == 2700  (30 Hz에서 90초)
score(side) = 그쪽의 살아 있는 모델 m 전체에 대한 Σ floor(m.cost / m.squad_size)
승자        = 점수가 높은 쪽; 점수가 같으면 무승부
              (같은 틱에 양쪽 모두 전멸: 0 : 0, 무승부)
```

- 죽음은 틱마다 끝에 정해지므로([§6](#6-피해-파이프라인)), 같은 틱에 양쪽이 모두 전멸한 채로 라운드가 끝날 수 있다.
- 한쪽의 점수는 그쪽이 상대 플레이어에게 주는 피해다. 플레이어 피해가 매치에 걸쳐 어떻게 쌓이는지는 이 사양 모음 밖이다.
- 모델당 점수: Scout Swarm 2, Rifle Squad 8, Auto Cannon 75, Shield Guard 150, Fast Raider 58, Interceptor 50, Field Support 200, Railgun 250, Sky Bomber 275, Artillery Platform 300.
- 모든 분대는 다음 라운드에 온전한 상태로 돌아온다([배치와 위치 지정 §6](Deployment%E2%80%90and%E2%80%90Placement#6-라운드-간-유지)).

## 9. 테스트 케이스

정수 테스트는 정확히 같은지 비교한다. 테스트마다 다루는 규칙의 출처를 적는다.

### 9.1 방어력 파이프라인 [기본]

| ID | raw | armor | shield | 기대 `hp_damage` |
|---|---:|---:|---:|---:|
| A1 | 22 | 0 | 0 | 22 |
| A2 | 22 | 20 | 0 | 2 |
| A3 | 600 | 20 | 0 | 580 |
| A4 | 5 | 5 | 0 | 1 |
| A5 | 5 | 6 | 0 | 1 |

### 9.2 Scout 연속 명중 [기본 값]

모델: hp 45, armor 0, shield 0. raw 22를 세 번, 각각 다른 틱에 준다.

| 명중 | 기대 남은 hp | 파괴 |
|---:|---:|---|
| 1 | 23 | false |
| 2 | 1 | false |
| 3 | 0 | true |

### 9.3 실드 케이스

[결정 [D-05](Implementation%E2%80%90Decisions#d-05-실드와-방어력의-상호작용)]. 모델: hp 2000, armor 20.

| ID | 맞기 전 실드 | raw | 기대 실드 | 기대 hp |
|---|---:|---:|---:|---:|
| S1 전부 흡수 | 500 | 50 | 450 | 2000 |
| S2 정확히 소진 | 500 | 500 | 0 | 2000 |
| S3 남는 피해 버림 | 500 | 600 | 0 | 2000 |
| S4 실드 없음 | 0 | 600 | 0 | 1420 |
| S5 어떤 공격이든 통째로 흡수 | 1 | 10000 | 0 | 2000 |

### 9.4 Railgun 대 Shield Guard 연속 명중

[결정 [D-05](Implementation%E2%80%90Decisions#d-05-실드와-방어력의-상호작용)]. 모델: shield 500, hp 2000, armor 20. raw 600을 다섯 번, 각각 다른 틱에 준다.

명중마다 기대 hp: `2000, 1420, 840, 260, 0`. 첫 명중은 실드만 벗겨 내고, 다섯 번째에 파괴된다. 발사 거리가 일정하면 첫 명중과 다섯 번째 명중은 `4 * attack_interval = 12.0초` 떨어진다. 이 값은 투사체 비행 시간과 교전까지의 지연을 빼므로 처치 시간이 아니다.

### 9.5 범위 피해 레이어 필터와 한 번만 들어가는 피해

[기본 레이어 규칙, 결정된 범위 피해 규칙]. 모든 피해자: armor 0, 실드 없음, hp 충분히 큼.

**9.5a 스크립트 궤적, 직접 대상 없음.** Sky Bomber 포탄(`target_layer = Ground`, `splash_radius = 7`, `damage = 300`)이 지면의 점 P에서 기폭한다. 적 모델과 P까지의 `hitbox_distance`: G1 지상 0 m(P 위에 섬), G2 지상 6.9 m, G3 지상 7.1 m, A1 공중 1.0 m.

기대: G1과 G2는 raw 300으로 `apply_damage`를 한 번씩 받는다. G3(반지름 밖)와 A1(허용되지 않은 레이어)은 받지 않는다.

**9.5b 직접 대상이 있는 직선탄.** Auto Cannon 탄(`splash_radius = 2.5`, `damage = 22`)이 대상 G1에 맞는다. 다른 적 모델: 히트박스 거리 2.4 m의 지상 G2, 2.6 m의 지상 G3.

기대: G1은 22를 한 번만 받고(44가 아님), G2는 22를 받으며, G3는 아무것도 받지 않는다.

### 9.6 모델별 일제 사격 [결정]

설정: 살아 있는 모델 넷이 각자 대상과 교전 중인 Interceptor 분대 하나(`squad_size = 4`, `hits_or_shots_per_attack = 2`). 공격 한 주기를 쏜다.

기대: 투사체가 모두 8개 생긴다. 모델마다 자기 투사체 두 개는 같은 대상 핸들을 가리킨다.

### 9.7 근접은 투사체를 만들지 않음 [기본]

설정: 6 m 안의 대상과 교전 중인 Scout Swarm 모델. 공격 한 번을 한다.

기대: `ProjectileInstance` 0개. raw 7인 피해 사건이 정확히 `hits_or_shots_per_attack = 1`개 생긴다.

### 9.8 버려진 탄

[결정 [D-22](Implementation%E2%80%90Decisions#d-22-직사-명중-판정)]

설정: Railgun이 대상 T에게 쏜다. 탄이 닿기 전에 T가 다른 피해로 틱 끝에 죽는다. 탄의 경로 위에 다른 적 모델이 서 있다.

기대: 투사체는 피해 사건 없이 사라진다. 경로 위의 모델은 맞지 않는다.

### 9.9 대상 유지

[결정 [D-20](Implementation%E2%80%90Decisions#d-20-대상-유지)]

설정: 모델 M이 자기 사거리의 80%에 있는 대상 A와 교전 중이다. 그다음 적 B가 M의 사거리 30% 거리로 들어온다.

기대: M은 계속 A를 쏜다. A가 죽거나 M의 사거리 밖으로 나가면, M은 그 틱에 다시 골라 B와 교전한다.

### 9.10 라운드 점수

[결정 [D-24](Implementation%E2%80%90Decisions#d-24-라운드-종료와-점수)]

설정: 시간이 다 됐을 때 플레이어 쪽에는 Scout Swarm 모델 5개와 Railgun 1개가, 상대 쪽에는 Auto Cannon 모델 2개가 살아 있다.

기대: 플레이어 점수 `5 × 2 + 250 = 260`, 상대 점수 `2 × 75 = 150`. 플레이어가 라운드를 이긴다.
