# bayonet — 총검술 스킬 (소총 + 총검 · 사격 ↔ 근접 전환)

소총 끝에 총검을 달고, 사격 사선과 근접 찌르기·베기를 한 몸동작으로 넘나드는 총검술.
개머리판(스톡)을 어깨에 얹은 사격 자세와, 총검을 앞으로 내민 근접 자세를 키프레임으로 잇는다.

연출·시뮬레이션용 동작 어휘다. 실전 효능을 보장하지 않는다.
판정 수치는 Choreo 엔진의 2D 근사와 가정 상수 기반이다. 사격 구간은 choreo `action_blocking` 선언으로 검증한다.

## 자세와 모드

- 사격 자세(firing stance): 개머리판을 어깨 주머니에, 볼을 스톡에(cheek weld), 지원 손(off-hand)은 앞몸통(forend)에, 총구는 사선을 따라간다.
- 근접 자세(bayonet guard): 총을 허리 높이로 옮겨 총검 끝을 상대 목·가슴에 겨눈다. 지원 손은 앞몸통을 잡은 채.
- **전환 키프레임**: 사격 자세 → 총구를 위/옆으로 들며(사선 이탈) 한 발 전진 → 총검 자세 → 찌르기 → 회수 → 사격 자세 복귀.
  전환 프레임을 건너뛰고 사격 자세에서 바로 찌르기로 점프(텔레포트)하지 않는다.

## 두 손 그립 (stock / forend)

- 우세손(hand_r): 총 손잡이(그립). 방아쇠 손가락은 지시 전까지 방아쇠울 밖(trigger discipline).
- 지원 손(off-hand): 앞몸통(forend) 또는 탄창. 사격·총검 모두에서 손 위치를 고정한다(빈손·허공 잡기 금지).
- 총검 하나에 총 하나: 소품을 복제하거나 총검이 총에서 떨어져 따로 날지 않는다(`attach(bayonet, rifle)`).

## 공격 궤적

- 총검 찌르기(thrust): 지원 손으로 앞몸통을 밀고, `thrust(target=chest, blade=1.1, dur=0.30)` — 리치는 팔 0.7 + 총검 1.1 ≈ 1.8m.
- 총검 베기(strike): 총검으로 목·팔을 사선으로 벤다. `strike(target=torso, arc=diagonal, blade=1.1, dur=0.30)`.
- 개머리판 타격(pommel): 근접에서 스톡으로 친다. 리치 0.80m.
- 찌르기 후 회수: 총을 뒤로 당겼다가 다음 키프레임으로 잇는다.

## 사격 사선과 진영 분리

- 사격 전에 사선(line of fire)을 선언한다: 표적은 적(enemy) 하나, 사선 위에 아군이 없어야 한다(아군 → 아군 오사 금지).
- 총구는 사격 중에만 사선을 따라간다. 총구를 아군 쪽으로 쓸며 돌리지 않는다.
- `action_blocking` 선언: `verb: "shoot"`, `range: "ranged"`, `target` = enemy, `line` = 확보된 사선,
  `off_hand` = `support-hand grip` 또는 `off-hand tucked at chest`.
- **총구 사선 연속성**: 사격 → 근접 전환에서 총구가 위/바깥으로 들리며 사선에서 빠지는 방향을 명시한다.
  반대로 근접 → 사격 복귀에서는 총구가 좌우가 아니라 정면 사선 위로 올라온다.
- 같은 씬에서 아군과 적이 섞이지 않게 `faction: ally | enemy`와 실루엣·색 대비를 함께 선언한다.

## 풋워크

- 사격: 발을 벌리고 무릎을 살짝 굽힌 자세 유지(한 걸음 전후 이동).
- 찌르기 진입: 지원발 앞으로 반보 → 총검을 앞으로 밀며 뒷발 유지.
- `movements`로 허가된 이동(예: lane_change)만 한다. 선언 없는 교차는 lint 오류다.

## 타이밍

- 사격 간격: 발사 → 반동 회복 → 다음 발사. 반동 회복 시간 안에 연사하면 몸통이 흔들린다.
- 전환: 탄이 떨어지거나 적이 사거리 안으로 붙으면 바로 총검 자세로 전환한다.
- 찌르기 방어는 미리 겨눈 상태로 선언한다(delay ≤ dur).

## Choreo DSL 예시

근접 구간(결투 엔진, 위 선언과 함께 실행 검증됨):

```
physics preset=realistic
actor R = biped(mass=75, scale=1.0)
actor E = biped(mass=85, scale=1.0)
prop rifle = rigid(mass=3.8)
prop bayonet = rigid(mass=0.4)
prop club = rigid(mass=1.2)
attach(rifle, R.hand_r)
attach(bayonet, rifle)
attach(club, E.hand_r)
R at(-0.9, 0)
E at(0.9, 0)
```

```
E | stance(guard) | strike(target=head, arc=vertical, blade=0.9, dur=0.34)
R | parry(contact=mid_blade, delay=0.10) | thrust(target=chest, blade=1.1, dur=0.30)
E | parry(contact=forte, delay=0.12)
R | strike(target=torso, arc=diagonal, blade=1.1, dur=0.30)
E | parry(contact=mid_blade, delay=0.10)
R | thrust(target=face, blade=1.1, dur=0.28)
E | parry(contact=mid_blade, delay=0.09) | escape(dur=0.50)
```

사격 구간 + 총검 전환(액션 블로킹 선언, `validate_blocking` passed):

```json
{
  "layout": "diagonal_3q",
  "cast": [
    {"id": "rifleman", "faction": "ally", "lane": "center", "facing": "outward",
     "weapon": "rifle", "off_hand": "support-hand grip",
     "silhouette": "olive field jacket, dark trousers", "colors": ["#6B7A4F"]},
    {"id": "spotter", "faction": "ally", "lane": "left", "at": [-1.4, 0.3], "facing": "outward",
     "weapon": "sidearm", "off_hand": "off-hand tucked at chest",
     "silhouette": "gray-blue raincoat", "colors": ["#5B6E8C"]},
    {"id": "raider", "faction": "enemy", "zone": "midground_center",
     "silhouette": "black ragged cloak", "colors": ["#1A1A1A"]},
    {"id": "raider2", "faction": "enemy", "zone": "foreground_right",
     "silhouette": "dark mud-brown tattered coat", "colors": ["#2B241C"]}
  ],
  "actions": [
    {"actor": "rifleman", "verb": "shoot", "target": "raider", "range": "ranged",
     "off_hand": "support-hand grip", "line": "clear lane above the spotter's shoulder to the midground enemy"},
    {"actor": "rifleman", "verb": "thrust", "target": "raider2", "range": "melee",
     "contact": {"part": "bayonet tip -> chest", "distance_m": 0.8},
     "causation": {"contact_part": "bayonet tip -> chest", "force_dir": "backward",
                   "collapse": "stumbles back and drops to one knee"}}
  ]
}
```

## lint 주의점

- 결투 엔진(`engine.py`)에는 사격·총검 verb가 없다: 근접 구간은 `thrust`/`strike`로, 사격 구간은 `action_blocking`의 `shoot`로 나눠 선언한다.
- `attach(bayonet, rifle)` — 총검은 총의 자식으로 붙인다. 따로 손에 붙이면 총검이 총에서 분리된다.
- 오사: `blocking_friendly_fire` — 사수 facing이 다른 아군을 향하거나 `line`이 등 뒤(`behind_self`)면 오류다.
- off-hand 고정: 총기 소지자는 `off_hand`(지원 손 그립)를 반드시 선언한다(`blocking_offhand_unpinned`).
- 근접 거리: `thrust`는 `contact.distance_m` 0.5~1.0m 대역, 넘어짐·밀림 원인이 필요하면 causation 3박자.
- 과장 금지: `muzzle flash`, `sparks`, `spinning brass casing` 같은 트리거 단어를 쓰지 않는다(`brief crisp muzzle pop`).

## 상대 유파 대응

- 창술 상대: 창 사거리(2.5m) 밖에서는 사격, 안으로 붙으면 총검 찌르기.
- 검도·HEMA 상대: 총검 사거리(1.8m)는 롱소드(1.8m)와 비슷하다. 찌르기로 먼저 겨누고, 붙으면 개머리판.
- 일반격투 상대: 붙으면 긴 총이 불리하다. 총으로 막고(parry) 개머리판·총검으로 거리를 만든다.
