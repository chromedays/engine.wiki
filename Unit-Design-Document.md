**[결정]** 태그가 붙은 규칙은 [구현 결정](Implementation%E2%80%90Decisions)에서 정한 것이다(2026-10-15).

## 관련 문서

| 문서 | 범위 |
|---|---|
| [전투 규칙](Combat%E2%80%90Rules) | 대상 선택, 이동, 공격 주기, 피해 파이프라인, 범위 피해, 라운드 종료와 점수 |
| [배치와 위치 지정](Deployment%E2%80%90and%E2%80%90Placement) | 전장, 격자 좌표, footprint, 회전, 배치 검증, 생성 위치, 라운드 간 유지 |
| [투사체 사양](Projectile%E2%80%90Spec) | 이동 방정식, 유도, 궤적, 충돌, 소멸 |
| [구현 결정](Implementation%E2%80%90Decisions) | 결정 기록(D-01~D-24)과 현재 빌드에 미치는 영향 |

## 시스템 개요

라운드제 전략 오토배틀러다. 플레이어는 배치 단계에서 분대를 산다. 그 뒤 전투는 한쪽이 전멸하거나 90초 제한에 닿을 때까지 자동으로 진행되고([D-24](Implementation%E2%80%90Decisions#d-24-라운드-종료와-점수)), 모든 분대는 다음 라운드에 온전한 상태로 돌아온다([D-18](Implementation%E2%80%90Decisions#d-18-footprint-유지)). 유닛별로 저작한 값은 모두 [유닛 수치](Unit%E2%80%90Stats)에 있다. 이 문서는 실행 중 객체 모델, 설정 계약, 유닛 상태 기계를 정의한다. 시뮬레이션은 30 Hz 고정 틱으로 돌며([D-01](Implementation%E2%80%90Decisions#d-01-시뮬레이션-타임스텝)), 엔진과 스레딩 모델은 정하지 않는다.

**알려진 불변 조건(현재 CSV 기준):**

- 조준 난수가 설정되어 있지 않다: 모든 유닛이 `launch_spread_deg = 0`, `aim_point_scatter_m = 0`이다. 전투는 [D-12](Implementation%E2%80%90Decisions#d-12-결정론)에서 정의한 대로 결정론적이다.
- `GuidedProjectile`을 쓰는 유닛은 정확히 하나(`U06 Interceptor`), `Melee`를 쓰는 유닛도 하나(`U01 Scout Swarm`)이고, 나머지 여덟은 `UnguidedProjectile`을 쓴다.

## 엔티티 모델

```text
UnitDefinition        CSV 레코드 하나; 로드한 뒤 바뀌지 않음
SquadInstance         구매한 분대 하나; ModelInstance squad_size개를 소유; 매치 내내 자기 footprint 유지
ModelInstance         모델 하나; HP, 실드, 트랜스폼, 대상 핸들, 교전 플래그, 공격 타이머
WeaponInstance        모델마다 하나; 자기 UnitDefinition에서 설정을 읽음
ProjectileInstance    WeaponInstance가 공격할 때 만듦; 이동 + 소멸 상태
```

**소유와 수명:**

- `UnitDefinition`은 로드할 때 한 번 만들어 공유한다. 구현은 실행 중에 이것을 바꿔서는 안 된다.
- `SquadInstance`는 매치 내내 자기 footprint에 남는다. 매 라운드 HP와 실드 HP가 가득 찬 모델 `squad_size`개를 모두 생성하며, 이전 라운드에 파괴된 모델도 포함한다([D-18](Implementation%E2%80%90Decisions#d-18-footprint-유지)). 한 라운드 안에서는 양쪽 모두에 살아 있는 모델이 하나라도 있는 동안 전투가 계속된다.
- `ModelInstance`는 자기 HP, 실드 HP, 트랜스폼(위치 + 방향), 현재 대상 핸들, 교전 플래그, 공격 쿨다운 타이머를 갖는다. 같은 분대의 두 모델은 HP를 나누지 않는다.
- `WeaponInstance`는 `ProjectileInstance`를 만든다. 근접 무기(Scout Swarm)는 투사체를 **하나도** 만들지 않는다. 공격은 6 m 사거리 안에서 즉시 피해 사건으로 처리된다. 사거리 값이 피해 트리거이며, 따로 물리적 접촉을 요구하지 않는다([D-13](Implementation%E2%80%90Decisions#d-13-근접-피해-전달)).

**설정이 아닌 실행 중 상태**(`unit_stats.csv`에 저장해서는 안 됨):

```text
Position, Velocity
Age, DistanceTraveled
CurrentTarget, Engaged, LastKnownTargetPosition
GuidanceActive
AttackCooldownRemaining
ShieldRemaining, PendingHpDamage
SpawnSlot
```

## 설정 계약

유닛별 값의 유일한 기준은 CSV다. 열 타입, 열거형, 단위, 빈칸과 0의 의미, 필드별 기본값은 [투사체 사양의 데이터 사전](Projectile%E2%80%90Spec#7-csv-데이터-사전)에 있다. 이 절은 로드할 때의 동작을 정한다.

### 로드 시 검증

**[결정]** 구현은 다음을 반드시 **로드 오류**로 다뤄야 한다(즉시 실패하고, 몰래 고치지 않음):

| 조건 | 오류 |
|---|---|
| `unit_id` 중복 | 로드 오류 |
| 수치 열에 잘못된 숫자 | 로드 오류 |
| 모르는 열거형 값 | 로드 오류 |
| `attack_interval` <= 0 | 로드 오류 |
| `attack_type = GuidedProjectile`인데 `turn_rate_deg_s`, `guidance_delay_s`, `guidance_mode` 중 빈칸이 있음 | 로드 오류 |
| `trajectory_mode = ScriptedArc`인데 `arc_height_m`이 빈칸 | 로드 오류 |
| `trajectory_mode = Straight`인데 `arc_height_m`이 있음 | 로드 오류 |
| `attack_type = Melee`인데 투사체 열이 하나라도 있음 | 로드 오류 |
| `radius_m` 또는 `height_m`이 빈칸이거나 <= 0 | 로드 오류 |
| `unit_layer = Air`인데 `altitude_m`이 빈칸이거나 <= 0 | 로드 오류 |
| `unit_layer = Ground`인데 `altitude_m`이 있음 | 로드 오류 |
| 어느 footprint 방향에서든 생성 배치 간격이 `2 × radius_m`보다 작음([배치와 위치 지정 §5](Deployment%E2%80%90and%E2%80%90Placement#5-생성-위치-배정)) | 로드 오류 |

### 빈칸과 0

- 빈칸은 "이 공격 방식에는 해당하지 않는 필드"라는 뜻이다. **단, 그 필드에 공통 기본값이 정의되어 있으면 예외다.** 이 문서 모음 전체에서 [투사체 사양의 데이터 사전](Projectile%E2%80%90Spec#7-csv-데이터-사전)에 적힌 규칙 하나를 쓴다.
- 0은 "필드를 적었고 값이 0"이라는 뜻이다(예: 등속 탄의 `forward_acceleration_mps2 = 0`, 장갑 없는 유닛의 `armor = 0`).
- `shield_hp`가 빈칸이면 실드가 없다. `shield_hp = 0`도 효과는 같지만 정해진 표기가 아니다.

### 역할은 메타데이터

`roles` 열은 표시와 분류용 메타데이터일 뿐이다. AI, 타게팅, 이동 동작을 바꿔서는 안 된다. 프로토타입에는 역할별 동작 훅이 없다.

## 유닛 생명주기

**[결정]** 참조 상태 기계([D-20](Implementation%E2%80%90Decisions#d-20-대상-유지), [D-21](Implementation%E2%80%90Decisions#d-21-사거리-측정과-정지-거리)). 겉으로 보이는 동작이 아래 전이 규칙과 같다면 구현은 상태를 더 써도 된다. `ModelDestroyed`는 **모델 단위** 상태다. 분대는 모델이 하나라도 살아 있는 동안 전투에 남는다.

```text
[라운드 시작: HP와 실드 HP 가득, 쿨다운 0으로 생성]
   |
   v
NoTarget --(유효한 적이 있음)--> Seeking --(대상이 사거리 안)--> Engaged
   ^                              |  ^                              |
   |                              |  +----(대상이 사거리를 벗어남)---+
   +--------(유효한 적 없음)-------+                                 |
   +<-------------(대상이 죽거나 무효가 됨: 즉시 다시 고름)-------------+

any --(틱 끝에 HP가 0이 됨)--> ModelDestroyed
```

**전이 규칙(규범, [전투 규칙 §2](Combat%E2%80%90Rules#2-대상-선택) 참고):**

| 출발 | 사건 | 도착 | 동작 |
|---|---|---|---|
| `NoTarget` | 유효한 적이 있음 | `Seeking` | 가장 가까운 유효한 적을 골라 그쪽으로 움직임 |
| `NoTarget` | 유효한 적이 없음 | `NoTarget` | 제자리에 있음. null을 향해 움직이지 않음 |
| `Seeking` | 0.25초(8틱) 지남 | `Seeking` | 가장 가까운 유효한 적을 다시 고름 |
| `Seeking` | 고른 대상이 죽거나 무효가 됨 | `Seeking` 또는 `NoTarget` | 즉시 다시 고름 |
| `Seeking` | 대상이 `range` 안 | `Engaged` | 대상을 고정. 무기가 준비되면 언제든 발사. `range`의 90% 안에 들 때까지 계속 접근 |
| `Engaged` | 대상이 `range`를 벗어남(살아 있음) | `Seeking` | 놓아주고 즉시 다시 고름 |
| `Engaged` | 대상이 죽거나 무효가 됨 | `Seeking`, `Engaged`, `NoTarget` | 놓아주고 즉시 다시 고름(같은 틱에 새 대상과 교전할 수 있음) |
| any | 틱 끝에 HP가 0이 됨 | `ModelDestroyed` | 모델을 없앰. 분대는 다른 모델이 살아 있는 동안 남음 |

예전에 정해지지 않았던 스케줄 문제는 모두 결정되었다: 틱 속도([D-01](Implementation%E2%80%90Decisions#d-01-시뮬레이션-타임스텝)), 첫 공격 시점([D-02](Implementation%E2%80%90Decisions#d-02-첫-공격-시점)), 같은 거리 동률([D-03](Implementation%E2%80%90Decisions#d-03-같은-거리-대상의-동률-처리)), 대상이 바뀔 때의 쿨다운([D-04](Implementation%E2%80%90Decisions#d-04-대상이-바뀔-때의-쿨다운)), 동시 공격과 죽음([D-24](Implementation%E2%80%90Decisions#d-24-라운드-종료와-점수)).

## 틱별 처리 순서

**[결정]** 정해진 순서([D-01](Implementation%E2%80%90Decisions#d-01-시뮬레이션-타임스텝), [D-12](Implementation%E2%80%90Decisions#d-12-결정론), [D-24](Implementation%E2%80%90Decisions#d-24-라운드-종료와-점수)). 모델에 대한 모든 반복은 슬롯 순서로 돈다([D-03](Implementation%E2%80%90Decisions#d-03-같은-거리-대상의-동률-처리)). `dt = 1/30 s`.

```text
tick(round):
    살아 있는 ModelInstance마다:  update_target(model, tick)      # 전투 규칙 §2
    살아 있는 ModelInstance마다:  move(model)                     # 전투 규칙 §3
    separate(살아 있는 모든 모델)                                 # 밀기를 모아 한 번에 적용
    살아 있는 ModelInstance마다:                                  # 전투 규칙 §4–5
        if model.engaged and model.attack_cooldown <= 0:
            fire(model)                         # 근접 타격은 지금 적용; 투사체 생성
            model.attack_cooldown = attack_interval                   # 발사할 때만 초기화
        model.attack_cooldown = max(0, model.attack_cooldown - dt)
    ProjectileInstance마다, 정해진 순서로 (모든 소유자, 발사자가 살아 있든 파괴됐든):
        advance_and_resolve(p, dt)              # 투사체 사양 §1–5; 피해는 전투 규칙 §6
    살아 있는 ModelInstance마다:  end_of_tick(model)              # HP 피해 적용; 죽음은 함께
    tick += 1
    if round_over(): 라운드 점수 계산                              # 전투 규칙 §8
```

실드 피격은 피해 사건이 생기는 순서대로 실드 HP를 즉시 바꾼다. HP 피해는 `end_of_tick`까지 보류되므로, 이번 틱에 죽는 모델도 이번 틱의 공격은 한다. 이번 틱에 생긴 투사체는 같은 틱에 전진한다.

## 데이터 관계

```text
unit_stats.csv
    |
    v
UnitDefinition (불변)
    |
    +---> SquadInstance (매치 내내 자기 footprint에 유지)
            +---> ModelInstance[0..squad_size-1] (매 라운드 다시 생성)
                    |
                    +---> WeaponInstance
                            |
                            +---> ProjectileInstance[0..*] (일제 사격마다)
```

**개수 관계:**

- `SquadInstance.squad_size`는 `UnitDefinition.squad_size`에서 온다. 크기 1인 분대는 모델 하나와 HP 풀 하나를 가지며, 단일 유닛용 코드 경로를 따로 두지 않는다.
- `WeaponInstance.hits_or_shots_per_attack`은 공격 한 번이 만드는 `ProjectileInstance` 수(근접이면 피해 사건 수)를 정한다.
