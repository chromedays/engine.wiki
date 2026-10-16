태그: **[기본]** 원래 설계, **[결정]** [구현 결정](Implementation%E2%80%90Decisions)에서 정한 것(2026-10-15).

## 1. 격자 모델

**[기본]** 배치 전장은 정사각형 칸으로 된 직사각형 배열이다.

```text
Cell            (x, z) 정수 격자 좌표, 원점은 고정된 한 모서리
CellSize        한 변의 길이(미터)
```

**[결정]** `CellSize = 2 m`([D-17](Implementation%E2%80%90Decisions#d-17-배치-칸-크기와-전장-크기)). 구현은 이 값과 아래 전장 크기를 하드코딩하지 말고 설정에서 읽는 것이 좋다.

```text
cell(x, z).world_position = ((x + 0.5) * CellSize, 0, (z + 0.5) * CellSize)
distance_from_range(d)    = d / CellSize     # 미터 사거리 -> 칸 사거리
```

전투가 시작되면 이동은 월드 공간에서 연속적이고 격자는 더 관여하지 않는다([D-18](Implementation%E2%80%90Decisions#d-18-footprint-유지)).

### 1.1 전장 구성

**[결정]** ([D-17](Implementation%E2%80%90Decisions#d-17-배치-칸-크기와-전장-크기))

```text
전장            32칸 (x) × 68행 (z)  =  64 m × 136 m
플레이어 구역   행 0–13     (z = 0–28 m)
중립 지대       행 14–53    (z = 28–108 m)    배치 불가
상대 구역       행 54–67    (z = 108–136 m)
```

양쪽 맨 앞 행(13과 54)의 중심은 82 m, 양쪽 맨 뒤 행(0과 67)의 중심은 134 m 떨어져 있다. 현재 사거리로는 시작할 때 건너편에 닿는 것이 공성 유닛뿐이다:

| 유닛 | 사거리 | 자기 맨 앞 행에서 적 구역으로 닿는 깊이 | 자기 맨 뒤 행에서 |
|---|---:|---:|---:|
| U10 Artillery Platform | 130 m | 48 m | 22 m |
| U08 Railgun | 90 m | 8 m | — |
| U09 Sky Bomber | 85 m | 3 m | — |
| U02 Rifle Squad | 60 m | 22 m 전진해야 함 | — |
| U06 Interceptor | 55 m | 27 m 전진해야 함 | — |
| U03 Auto Cannon | 50 m | 32 m 전진해야 함 | — |

사거리를 다시 조정하면 이 표를 다시 확인한다. 중립 지대의 폭은 대부분의 유닛이 쏘기 전에 전진해야 하도록 정했다.

## 2. Footprint 표현

```text
Footprint { w: int, d: int }        # 칸 단위 폭 x 깊이; footprint_w, footprint_d에서
Rect { origin: (x, z), w: int, d: int }   # 원점 칸 모서리 + 크기
rect.origin: (x, z)                 # 가장 작은 칸; 배치가 돌려주는 모서리
rect.w = w                          # +x 방향 크기
rect.d = d                          # +z 방향 크기
```

유닛별 footprint는 CSV(`footprint_w x footprint_d`)로 고정되며, 게임 플레이 중에 바뀌지 않는다.

| 유닛 | w × d |
|---|---|
| U01 | 5 × 2 |
| U02 | 4 × 2 |
| U03 | 4 × 2 |
| U04 | 3 × 3 |
| U05 | 3 × 2 |
| U06 | 4 × 2 |
| U07 | 3 × 2 |
| U08 | 2 × 2 |
| U09 | 4 × 3 |
| U10 | 3 × 3 |

(실행할 때 CSV에서 읽는다. 이 표를 다시 하드코딩하지 않는다.)

## 3. 회전

**[기본]** 배치하는 동안 footprint를 90도 단위로 돌릴 수 있다.

```text
rotate(f, k):                       # k in {0, 1, 2, 3}, 시계 방향 4분의 1 회전 횟수
    if k mod 2 == 1: return Footprint(w = f.d, d = f.w)   # w와 d를 바꿈
    else:            return f                              # 0도 또는 180도
```

참고: 직사각형의 4분의 1 회전은 가로세로를 바꾸는 것이므로, 돌린 footprint도 칸 수는 같다. **[기본]** "가로" 방향은 "세로" 방향보다 모델을 옆으로(x 방향) 더 많이, 깊이로(z 방향) 더 적은 행으로 세운다([§5](#5-생성-위치-배정)). 배치 AI에게 이 차이는 메타데이터일 뿐이며 점유에는 영향을 주지 않는다.

## 4. 점유 검사

배치한 footprint끼리는 겹쳐서는 안 된다. 두 footprint의 칸 집합이 교차하면 겹친 것이다:

```text
rect_to_cells(rect): return { (x,z) for x in [rect.origin.x .. rect.origin.x + rect.w - 1]
                               for z in [rect.origin.z .. rect.origin.z + rect.d - 1] }

overlaps(rectA, rectB): return cells(rectA) ∩ cells(rectB) != {}
```

배치는 놓는 쪽의 배치 구역([§1.1](#11-전장-구성)) 안에 있어야 한다. 구역을 벗어나는 footprint는 거절한다.

```text
can_place(board, side, footprint, origin, k):
    r = rotate(footprint, k)                 # Footprint{w,d}
    candidate = Rect(origin, r.w, r.d)
    if not in_zone(board, side, candidate): return false
    return not any(overlaps(candidate, occ) for occ in board.occupied_rects)
```

`Rect`는 `origin`을 명시적으로 갖고, `Footprint`는 크기 쌍일 뿐이다. 회전은 크기만 바꾸며, 원점 칸은 호출하는 쪽이 정하거나 유지한다.

같은 결과를 내는 O(1) 구간 검사(칸 집합을 만들지 않음):

```text
overlaps(rectA, rectB) =
    rectA.origin.x < rectB.origin.x + rectB.w AND rectA.origin.x + rectA.w > rectB.origin.x AND
    rectA.origin.z < rectB.origin.z + rectB.d AND rectA.origin.z + rectA.d > rectB.origin.z
```

**[결정]** 거절은 사유와 함께 배치 UI에 알린다. 사유는 `OVERLAP`, `OUT_OF_BOUNDS`(놓는 쪽의 구역 밖), `LOCKED`(이전 라운드에 놓은 분대, [§6](#6-라운드-간-유지)) 중 하나다. 몰래 고치거나 옮기지 않는다.

## 5. 생성 위치 배정

**[기본]** 구매 한 번이 footprint 하나를 차지하고, 분대의 모델은 그 영역 안에서 생성된다.

**[결정]** 모델은 회전한 뒤의 footprint 비율에 맞춘, 정사각형에 가까운 격자로 선다([D-07](Implementation%E2%80%90Decisions#d-07-분대-생성-간격)):

```text
spawn_points(rect, squad_size, altitude) -> [Vector3]      # 회전한 뒤의 rect; 결정론적
    W = rect.w * CellSize;  D = rect.d * CellSize           # 미터 단위 footprint 크기
    columns = ceil(sqrt(squad_size * W / D)), [1, squad_size]로 제한
    rows    = ceil(squad_size / columns)
    corner  = (rect.origin.x * CellSize, 0, rect.origin.z * CellSize)
    for i in 0 .. squad_size - 1:                            # 배치 순서 = 분대 안의 슬롯 순서 (D-03)
        row    = i div columns;  col = i mod columns
        in_row = min(columns, squad_size - row * columns)    # 다 차지 않은 마지막 행은 가운데로
        x = (col + 0.5 + (columns - in_row) / 2) * W / columns
        z = (row + 0.5) * D / rows
        yield corner + (x, altitude, z)                      # 공중은 altitude_m, 지상은 0

spacing = min(W / columns, D / rows)
```

요구 사항:

- `(rect, squad_size, altitude)`가 같으면 결과가 같다.
- 개수는 정확히 `squad_size`다. 모델이 하나인 분대는 footprint 중심에 선다.
- **두** 방향 모두에서 `spacing >= 2 × radius_m`이며, 로드할 때 검사한다([유닛 설계 문서](Unit-Design-Document#로드-시-검증)). 모델마다 자기 몫의 가운데에 서므로, 이 조건이 지켜지면 모든 히트박스가 footprint 안에 들어간다.

계산 예(CellSize 2 m):

| 유닛 | footprint (m) | 격자 (열 × 행) | 간격 x × z (m) | 돌린 footprint | 돌린 격자 | 돌린 간격 (m) | `radius_m` 한도 |
|---|---|---|---|---|---|---|---|
| U01 Scout Swarm (24) | 10 × 4 | 8 × 3 | 1.25 × 1.33 | 4 × 10 | 4 × 6 | 1.00 × 1.67 | ≤ 0.50 |
| U02 Rifle Squad (12) | 8 × 4 | 5 × 3 (마지막 행 2) | 1.60 × 1.33 | 4 × 8 | 3 × 4 | 1.33 × 2.00 | ≤ 0.67 |
| U03 Auto Cannon (2) | 8 × 4 | 2 × 1 | 4.00 × 4.00 | 4 × 8 | 1 × 2 | 4.00 × 4.00 | ≤ 2.00 |
| U05 Fast Raider (3) | 6 × 4 | 3 × 1 | 2.00 × 4.00 | 4 × 6 | 2 × 2 (마지막 행 1) | 2.00 × 3.00 | ≤ 1.00 |
| U06 Interceptor (4) | 8 × 4 | 3 × 2 (마지막 행 1) | 2.67 × 2.00 | 4 × 8 | 2 × 2 | 2.00 × 4.00 | ≤ 1.00 |

모델이 하나인 분대는 footprint 중심에 서며, 한도는 footprint 짧은 변의 절반이다.

**footprint당 모델 수는 칸 수에 묶이지 않는다.** 로스터는 일부러 한 칸에 여러 모델을 놓는다. Scout Swarm은 5 × 2(10칸) footprint에 모델 24개를 생성한다. 수용량은 위의 간격 규칙으로만 제한된다.

**[결정]** 공중 모델은 자기 `altitude_m`에서 생성된다([D-08](Implementation%E2%80%90Decisions#d-08-공중-고도)).

## 6. 라운드 간 유지

**[결정]** ([D-18](Implementation%E2%80%90Decisions#d-18-footprint-유지))

- 놓인 분대는 매치가 끝날 때까지 자기 footprint를 유지한다. footprint는 라운드 사이에도, 전투 중에도 예약된 상태로 남는다.
- 배치 단계 동안 **그 단계에서** 산 분대는 단계가 끝날 때까지 옮기거나, 돌리거나, 전액 환불로 뺄 수 있다.
- 이전 라운드에 놓은 분대는 **고정**된다. 옮기거나, 돌리거나, 빼려고 하면 `LOCKED`로 거절한다.
- 라운드가 시작되면 모든 분대가 자기 footprint에 모든 모델을 HP와 실드 HP가 가득 찬 채로 생성한다([§5](#5-생성-위치-배정)). 이전 라운드에 파괴된 모델도 마찬가지다.
- 전투 중에는 격자가 관여하지 않으며, 모델은 월드 공간에서 연속적으로 움직인다.
