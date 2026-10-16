유닛별 기준 설정이다. 아래의 원본 CSV(`unit_stats.csv`)가 기준이고, 표는 같은 데이터를 행과 열을 바꿔 보여 주는 읽기 전용 보기다. 둘이 다르면 CSV가 이긴다. 열 타입, 단위, 빈칸과 0의 의미, 공통 기본값은 [투사체 사양의 데이터 사전](Projectile%E2%80%90Spec#7-csv-데이터-사전)에 있다.

빈칸(—로 표시)은 그 필드가 그 유닛의 공격 방식에 해당하지 않는다는 뜻이다. 단, 그 필드에 공통 기본값이 정의되어 있으면 예외다.

`radius_m`, `height_m`, `altitude_m`(히트박스와 비행 고도)은 2026-10-15에 결정 [D-06](Implementation%E2%80%90Decisions#d-06-충돌-형상과-히트박스)과 [D-08](Implementation%E2%80%90Decisions#d-08-공중-고도)로 더했다. 모든 분대가 두 방향 모두에서 [배치와 위치 지정 §5](Deployment%E2%80%90and%E2%80%90Placement#5-생성-위치-배정)의 생성 간격 검사를 통과한다.

## 유닛별 수치

| 필드 | U01 | U02 | U03 | U04 | U05 | U06 | U07 | U08 | U09 | U10 |
|---|---|---|---|---|---|---|---|---|---|---|
| `name` | Scout Swarm | Rifle Squad | Auto Cannon | Shield Guard | Fast Raider | Interceptor | Field Support | Railgun | Sky Bomber | Artillery Platform |
| `cost` | 50 | 100 | 150 | 150 | 175 | 200 | 200 | 250 | 275 | 300 |
| `squad_size` | 24 | 12 | 2 | 1 | 3 | 4 | 1 | 1 | 1 | 1 |
| `roles` | Chaff/Screen, Flanker | Chaff/Screen, Anti-Air | Chaff Clear, Midline DPS | Tank/Anchor, Support(future) | Flanker/Diver, Carry | Anti-Air, Chaff Clear | Support(future), Control(future) | Anti-Tank, Carry | Siege, Chaff Clear | Siege, Chaff Clear |
| `unit_layer` | Ground | Ground | Ground | Ground | Ground | Air | Ground | Ground | Air | Ground |
| `target_layer` | Ground | Both | Ground | Ground | Ground | Both | Ground | Ground | Ground | Ground |
| `footprint_w` | 5 | 4 | 4 | 3 | 3 | 4 | 3 | 2 | 4 | 3 |
| `footprint_d` | 2 | 2 | 2 | 3 | 2 | 2 | 2 | 2 | 3 | 3 |
| `radius_m` | 0.5 | 0.6 | 1.2 | 2.0 | 0.9 | 0.9 | 1.5 | 1.2 | 2.5 | 2.0 |
| `height_m` | 0.8 | 1.8 | 2.0 | 3.5 | 1.2 | 0.6 | 2.5 | 2.5 | 1.5 | 3.0 |
| `altitude_m` | — | — | — | — | — | 10 | — | — | 10 | — |
| `hp` | 45 | 80 | 450 | 2000 | 260 | 230 | 700 | 750 | 1050 | 900 |
| `armor` | 0 | 0 | 5 | 20 | 0 | 0 | 5 | 5 | 5 | 10 |
| `shield_hp` | — | — | — | 500 | — | — | — | — | — | — |
| `move_speed` | 15 | 7 | 7 | 5 | 18 | 20 | 6 | 6 | 9 | 3 |
| `range` | 6 | 60 | 50 | 12 | 10 | 55 | 35 | 90 | 85 | 130 |
| `damage` | 7 | 13 | 22 | 50 | 75 | 32 | 15 | 600 | 300 | 350 |
| `attack_interval` | 0.7 | 0.65 | 0.25 | 1.5 | 0.7 | 0.45 | 1.0 | 3.0 | 3.5 | 4.0 |
| `hits_or_shots_per_attack` | 1 | 1 | 2 | 1 | 1 | 2 | 1 | 1 | 1 | 1 |
| `splash_radius` | 0 | 0 | 2.5 | 0 | 0 | 0 | 0 | 0 | 7 | 8 |
| `attack_type` | Melee | UnguidedProjectile | UnguidedProjectile | UnguidedProjectile | UnguidedProjectile | GuidedProjectile | UnguidedProjectile | UnguidedProjectile | UnguidedProjectile | UnguidedProjectile |
| `initial_speed_mps` | — | 180 | 140 | 80 | 140 | 50 | 120 | 400 | 45 | 55 |
| `forward_acceleration_mps2` | — | 0 | 0 | 0 | 0 | 100 | 0 | 0 | 0 | 0 |
| `max_speed_mps` | — | — | — | — | — | 120 | — | — | — | — |
| `lifetime_s` | — | 1.0 | 1.0 | 0.5 | 0.5 | 2.5 | 1.0 | 0.5 | 5.0 | 6.0 |
| `max_travel_m` | — | 90 | 80 | 25 | 40 | 200 | 60 | 130 | 200 | 260 |
| `collision_radius_m` | — | 0.05 | 0.12 | 0.15 | 0.1 | 0.15 | 0.1 | 0.08 | 0.25 | 0.35 |
| `gravity_scale` | — | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `turn_rate_deg_s` | — | — | — | — | — | 240 | — | — | — | — |
| `guidance_delay_s` | — | — | — | — | — | 0.05 | — | — | — | — |
| `guidance_mode` | — | — | — | — | — | PredictiveInterception | — | — | — | — |
| `aim_point_scatter_m` | — | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `launch_spread_deg` | — | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `piercing_count` | — | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `interceptable` | — | false | false | false | false | false | false | false | false | false |
| `projectile_hp` | — | — | — | — | — | — | — | — | — | — |
| `trajectory_mode` | — | Straight | Straight | Straight | Straight | Straight | Straight | Straight | ScriptedArc | ScriptedArc |
| `arc_height_m` | — | — | — | — | — | — | — | — | 20 | 30 |
| `retargeting_allowed` | — | — | — | — | — | false | — | — | false | false |
| `target_loss_behavior` | — | — | — | — | — | ContinueStraight | — | — | — | — |
| `target_leading` | — | true | true | true | true | true | true | true | false | false |

## 원본 CSV

```csv
unit_id,name,cost,squad_size,roles,unit_layer,target_layer,footprint_w,footprint_d,radius_m,height_m,altitude_m,hp,armor,shield_hp,move_speed,range,damage,attack_interval,hits_or_shots_per_attack,splash_radius,attack_type,initial_speed_mps,forward_acceleration_mps2,max_speed_mps,lifetime_s,max_travel_m,collision_radius_m,gravity_scale,turn_rate_deg_s,guidance_delay_s,guidance_mode,aim_point_scatter_m,launch_spread_deg,piercing_count,interceptable,projectile_hp,trajectory_mode,arc_height_m,retargeting_allowed,target_loss_behavior,target_leading
U01,Scout Swarm,50,24,"Chaff/Screen,Flanker",Ground,Ground,5,2,0.5,0.8,,45,0,,15,6,7,0.7,1,0,Melee,,,,,,,,,,,,,,,,,,,,
U02,Rifle Squad,100,12,"Chaff/Screen,Anti-Air",Ground,Both,4,2,0.6,1.8,,80,0,,7,60,13,0.65,1,0,UnguidedProjectile,180,0,,1.0,90,0.05,0,,,,0,0,0,false,,Straight,,,,true
U03,Auto Cannon,150,2,"Chaff Clear,Midline DPS",Ground,Ground,4,2,1.2,2.0,,450,5,,7,50,22,0.25,2,2.5,UnguidedProjectile,140,0,,1.0,80,0.12,0,,,,0,0,0,false,,Straight,,,,true
U04,Shield Guard,150,1,"Tank/Anchor,Support(future)",Ground,Ground,3,3,2.0,3.5,,2000,20,500,5,12,50,1.5,1,0,UnguidedProjectile,80,0,,0.5,25,0.15,0,,,,0,0,0,false,,Straight,,,,true
U05,Fast Raider,175,3,"Flanker/Diver,Carry",Ground,Ground,3,2,0.9,1.2,,260,0,,18,10,75,0.7,1,0,UnguidedProjectile,140,0,,0.5,40,0.1,0,,,,0,0,0,false,,Straight,,,,true
U06,Interceptor,200,4,"Anti-Air,Chaff Clear",Air,Both,4,2,0.9,0.6,10,230,0,,20,55,32,0.45,2,0,GuidedProjectile,50,100,120,2.5,200,0.15,0,240,0.05,PredictiveInterception,0,0,0,false,,Straight,,false,ContinueStraight,true
U07,Field Support,200,1,"Support(future),Control(future)",Ground,Ground,3,2,1.5,2.5,,700,5,,6,35,15,1.0,1,0,UnguidedProjectile,120,0,,1.0,60,0.1,0,,,,0,0,0,false,,Straight,,,,true
U08,Railgun,250,1,"Anti-Tank,Carry",Ground,Ground,2,2,1.2,2.5,,750,5,,6,90,600,3.0,1,0,UnguidedProjectile,400,0,,0.5,130,0.08,0,,,,0,0,0,false,,Straight,,,,true
U09,Sky Bomber,275,1,"Siege,Chaff Clear",Air,Ground,4,3,2.5,1.5,10,1050,5,,9,85,300,3.5,1,7,UnguidedProjectile,45,0,,5.0,200,0.25,0,,,,0,0,0,false,,ScriptedArc,20,false,,false
U10,Artillery Platform,300,1,"Siege,Chaff Clear",Ground,Ground,3,3,2.0,3.0,,900,10,,3,130,350,4.0,1,8,UnguidedProjectile,55,0,,6.0,260,0.35,0,,,,0,0,0,false,,ScriptedArc,30,false,,false
```
