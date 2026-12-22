# firearms — 사격술 스킬 (권총·카빈·산탄총)

권총·카빈(소총)·산탄총의 사격 기본기. 총열 축(보어 축) 정렬과 반동 사슬, 아군 오사를 막는 진영 분리·사선 차단,
실물 스케일의 탄피·머즐 플래시, 재장전·불발 키프레임을 한 어휘로 묶는다.
2026-12-19 〈좀비 대량 학살전〉 4컷 실사 실패 포스트모템(아군 오사·주먹만 한 탄피·몸통 불꽃·빈손 내밀고 사격)의
교정 원칙을 그대로 반영한다.

연출·시뮬레이션용 동작 어휘다. 실전 효능을 보장하지 않는다.
Choreo 결투 DSL(`engine.py`)에는 사격 verb가 없다. 사격 구간은 choreo `action_blocking` 선언(`validate_blocking`, verdict/1)으로 검증한다.

## 무기별 기본 (handgun / carbine / shotgun)

- **권총(handgun/pistol)**: 두 손 양수 그립(two-handed pistol grip), 팔을 눈 높이로 펴고 가늠쇠–가늠자–표적을 일직선에 얹는다.
  손목 반동이 가장 작지만 총구가 위로 들린다(muzzle rise).
- **카빈(carbine/rifle)**: 개머리판을 어깨 주머니에 밀착, 볼을 스톡에(cheek weld), 지원 손은 앞몸통(forend). 반동 충격이 어깨로 간다.
- **산탄총(shotgun)**: 스톡을 어깨에 단단히 받치고 몸을 살짝 기울여 반동을 흡수한다. 탄피(셸)는 자동 배출되지 않고 손으로 회수(shuck)한다.

## 사격 자세와 그립

- 지원 손(off-hand)을 반드시 고정한다: `two-handed pistol grip`(권총) 또는 `support-hand grip`(카빈·산탄총 앞몸통)
  / `off-hand tucked at chest`·`off-hand tucked at hip guard`(한 손 사격).
- 방아쇠 손가락은 발사 지시 전까지 방아쇠울 밖에 둔다(trigger discipline). 방아쇠 손에는 다른 사물을 쥐지 않는다.
- 잡기(grapple)·권총 휘두르기(pistol whip)와 사격을 한 동작에 섞지 않는다. 각각 별도 동작으로 나눈다.

## 총열 축과 반동 사슬 (wrist → elbow → shoulder → torso)

- **보어 축(bore axis)**: 눈 → 조준기 → 총구 → 표적이 한쪽 일직선이다. 발사 순간 총열은 이 축 위에 있고,
  반동으로 총구가 위로 들리면(muzzle rise) 다음 발사 전에 축을 다시 정렬한다.
- **반동 벡터 사슬**: `손목(wrist) → 팔꿈치(elbow) → 어깨(shoulder) → 몸통(torso)` 순서로 힘이 전달된다.
  권총은 손목이 먼저 꺾이고, 카빈·산탄총은 어깨·몸통이 먼저 밀린다.
- 반동은 질량에 비례한다: 같은 탄이라도 가벼운 사수·가벼운 총은 더 크게 밀리고, 무거운 사수는 몸통이 흡수한다.
- 반동은 1프레임 스냅이 아니라 `발사 → 총구 상승 → 몸통 회복 → 재조준` 순서의 키프레임으로 적는다.

## 사선과 진영 분리 (아군 오사 방지)

- `faction: ally | enemy`를 cast마다 선언한다. 사격은 **적(enemy) 너머로 확보된 사선**에서만 가능하다.
- 아군 → 아군 사격·조준(타깃팅)은 금지다(`blocking_friendly_fire`). 사수는 `facing: outward`로 적만 향한다.
- 사선 위에 아군이 있거나 등 뒤 사선(`line: behind_self`)은 오류다. 사선은 "over the partner's shoulder gap…"처럼 명시한다.
- 표적 없는 사격(허공 사격)은 금지다. 총구를 아군 쪽으로 쓸며 돌리는 프레임을 만들지 않는다.
- 아군과 적군은 실루엣·색으로 분리한다(아군 밝은 셔츠·작업조끼, 적군 어두운 누더기 실루엣). 같은 실루엣·같은 색 공유는 오류다.

## 탄피·머즐 플래시 스케일 (realistic brass casing)

- **탄피 크기**: 9mm 권총 탄피는 길이 약 19mm·지름 9mm(손톱만 한 크기)다. 주먹만 한 탄피, 대포급 탄피를 만들지 않는다.
- **탄피 방출**: 권총·소총은 사수 기준 오른쪽 뒤·위(배출구 기준 오른쪽 2~4시 방향)로 탄피 1개씩만 짧게 튀어 바닥에 떨어진다.
  한 발 발사에 탄피 1개 — 탄피가 여러 개 튀거나 회전(brass spinning)하며 빛나는 연출은 쓰지 않는다.
- **머즐 플래시**: 한 프레임 정도의 `brief crisp muzzle pop`. 화면을 가득 채우는 `bright muzzle flash`, `muzzle flash floods the frame`,
  `sparks`(몸통 불꽃)는 금지다. 타격 이펙트는 `black liquid splash`만 쓴다.
- 산탄총은 자동 배출탄피 없이 손으로 회수(셸 케이스 1개)한다.

## 재장전·불발 키프레임 (reload / malfunction)

- **재장전(reload)**: ① 빈 탄창 배출(탄창 멈치, 탄창 떨어짐) → ② 예비 탄창 삽입 → ③ 슬라이드 전진(권총) / 볼트 릴리즈(카빈)
  → ④ 재조준. 키프레임마다 손 위치를 적는다(탄창을 잡는 손은 지원 손, 방아쇠 손은 방아쇠울 밖).
- **불발·걸림(malfunction)**: 탭–랙(관통) 3키프레임 — ① 탄창을 두드림(tap) ② 슬라이드·볼트를 당겨 배출(rack) ③ 재조준·발사(bang).
- 재장전·불발 처리 중에는 사격하지 않는다. 이전 탄창이 손에 남아 동시에 여러 탄창이 보이지 않는다.

## 소품 무결성 (anti-teleport / anti-duplicate weapon)

- 한 사람에 총 하나(`hand_r`에 고정). 총이 컷 안에서 갑자기 사라지거나 나타나지 않는다.
- 총이 손을 바꿔 순간이동하지 않는다. 왼손으로 넘기는 동작이 필요하면 그 전달 키프레임을 먼저 만든다.
- 같은 총이 화면에 둘로 복제되거나, 탄창·탄피가 이전 것과 겹쳐 보이지 않는다.
- 피격자 자세 변화(넘어짐·밀림)는 `[접촉 부위 → 힘 전달 방향 → 붕괴 자세]` 3박자로 적는다.

## 풋워크·타이밍

- 사격 자세 유지 중에는 발을 고정하거나 한 걸음만 옮긴다. 교차·등 뒤 이동은 `movements` 선언으로만.
- 발사 간격 = 반동 회복 시간. 회복 전 연사하면 총구가 사선 위로 떠 있다.
- 상대가 사거리 안으로 들어오면 총검술(bayonet)/근접으로 전환하거나 물러선다.

## Choreo DSL 예시

Choreo 결투 DSL(`engine.py`)은 사격·발사 verb를 파싱하지 않는다(`unsupported`). 사격 구간은 아래
`action_blocking` 선언으로 검증한다(verdict/1, `passed: true`, error·warning 0):

```json
{
  "layout": "diagonal_3q",
  "cast": [
    {"id": "shooter", "faction": "ally", "lane": "left", "at": [-1.6, 0.2], "facing": "outward",
     "weapon": "compact 9mm pistol", "off_hand": "two-handed pistol grip",
     "silhouette": "light-gray dress shirt, charcoal slacks", "colors": ["#C9C9C9"]},
    {"id": "partner", "faction": "ally", "lane": "center", "facing": "outward",
     "weapon": "shotgun", "off_hand": "support-hand grip",
     "silhouette": "faded navy work vest, beige pants", "colors": ["#3A4A6B"]},
    {"id": "raider", "faction": "enemy", "zone": "midground_left", "at": [1.4, 1.2],
     "silhouette": "dark gray ragged silhouette", "colors": ["#1E1E1E"]},
    {"id": "raider2", "faction": "enemy", "zone": "foreground_right",
     "silhouette": "black tattered silhouette", "colors": ["#101010"]}
  ],
  "actions": [
    {"actor": "shooter", "verb": "shoot", "target": "raider", "range": "ranged",
     "off_hand": "two-handed pistol grip", "line": "over the partner's shoulder gap to the midground enemy"},
    {"actor": "partner", "verb": "shoot", "target": "raider2", "range": "ranged",
     "off_hand": "support-hand grip", "line": "down the right lane to the foreground enemy"}
  ]
}
```

## lint 주의점

- `blocking_friendly_fire`: 아군 → 아군 사격·조준, 아군을 향한 facing, `line: behind_self` 같은 등 뒤 사선은 오류다.
- `blocking_offhand_unpinned`: 총기 캐스트·사격 action에 `off_hand` 고정이 없거나, 잡기와 사격을 한 action에 섞으면 오류다.
- `blocking_exaggeration_trigger`: `sparks`, `spinning brass casing`, `bright muzzle flash`, `muzzle flash floods the frame` 같은
  단어는 경고다. `brief crisp muzzle pop`, `black liquid splash`로 바꾼다.
- `blocking_move_unannounced`: weave·cross_behind·lane_change 같은 이동은 `movements`(종류·경로·시각) 선언이 있어야 통과한다.
- `blocking_physics_causation`: 넘어짐·밀림 결과만 쓰지 말고 `[접촉 부위 → 힘 방향 → 붕괴 자세]` 3박자를 적는다.
- `blocking_faction_contrast`: 아군·적군 실루엣·색이 겹치면 오류다(같은 색·같은 실루엣 공유 금지).
- 탄피 크기·방출 방향·머즐 플래시 스케일은 자동 lint가 아니라 프레임 눈 검수 항목이다.

## 상대 유파 대응

- 총검술(bayonet) 상대: 총검 사거리(1.8m) 안으로 들어오면 총검·개머리판에 밀린다. 사거리 밖에서 먼저 사격한다.
- 창술 상대: 창 사거리(2.5m) 밖에서 사격하고, 붙으면 물러선다.
- 검술 상대: 칼이 닿기 전 사거리(2m 이상)에서 사격한다. 탄이 떨어지면 재장전이 아니라 이탈이 먼저다.
- 일반격투 상대: 붙으면 총이 불리하다. 한 손 사격(`off-hand tucked at chest`)과 스텝으로 거리를 만든다.
