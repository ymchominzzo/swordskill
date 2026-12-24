# martial-arts-tricking — 마샬아츠 트리킹 스킬 (셋업·회전축·착지 연결)

무술 발차기와 아크로바틱을 결합한 퍼포먼스 동작 어휘. 명확한 셋업 스텝/피벗 → 회전축 설정 →
이륙 타이밍 → 공중 회전 발차기(`540 kick`, `720 kick`, `corkscrew`) → 착지 회복 →
다음 타격·기술로 모멘텀을 넘기는 흐름을 잠근다.
회전 수·점프 높이가 물리 프리셋을 넘으면 lint가 경고 수치를 보여 주지만 하드 차단하지 않는다(P0~P4 정책).
`physics preset=cinematic`/`cartoon`이나 `exaggerate=` 스타일 다이얼로 과장 정도를 조절한다.

자료 주의: 공개된 트리킹 기술 원리의 추상화다. 실전 효능을 보장하지 않는다.
연출·시뮬레이션용 동작 어휘다. 판정 수치는 Choreo 엔진의 2D 근사와 가정 상수 기반이다.
발차기·회전 구간은 choreo `action_blocking` 선언(`validate_blocking`)으로 검증한다.
`motion-chain/SKILL.md` 공통 잠금을 함께 확인한다.

## 상대 유파와의 구분

- **태권도·우슈 대비**: 태권도는 체임버–익스텐드–리체임버의 경기 발차기, 우슈는 정지·고정이 있는 품새·권장이다.
  트리킹은 상대와의 공방 없이도 셋업→공중 회전→착지→연결을 한 흐름으로 이어 붙이는 퍼포먼스 어휘다.
- **카포에라 대비**: 카포에라는 `ginga` 스웨이와 낮은 회피(`esquiva`/`negativa`)에 회전 발차기를 얹는다.
  트리킹은 높은 공중 회전축·이륙·착지 회복과 다음 기술로의 모멘텀 전달이 중심이다.
- **복싱·클린치 상대 대비**: 트리킹은 가드·그립이 없는 기술 세트다. 주먹 거리(0.5~0.8m) 포켓에서 셋업을 시작하면
  상대 주먹·팔꿈치에 먼저 맞는다. 트릭은 거리를 만든 뒤 피니시 박자에만 넣는다.

## 자세·셋업 (setup step / pivot)

- **셋업 스텝(setup step)**: 회전 전 마지막 디딤발을 확실히 찍는다. 발이 지면에 닿은 프레임과 골반 방향을 먼저 적는다.
- **피벗(pivot)**: 지지발 앞꿈치·발볼로 회전축을 세우고, 팔 스윙과 어깨 회전을 같은 방향으로 준비한다.
- 준비 자세: 무릎을 굽혀 수직 반동을 만들고, 시선은 첫 착지 지점(head spot)에 고정한다.
- 셋업 없는 즉발 회전 금지: 발이 지면을 떠나기 전에 회전축·팔 스윙·골반 회전이 시작돼야 한다.
- `cheat 720`처럼 셋업 스텝에서 회전을 얹는 변형도 셋업 스텝과 이륙 프레임을 먼저 적는다.

## 회전축·이륙 타이밍

- **540 kick**: 피벗 셋업 뒤 수직축 중심으로 몸을 약 1.5회전(540°) 시키며 뒤꿈치로 수평 원호 발차기를 넣는다.
  차는 다리는 접었다가 이륙 후 펴고, 어깨가 먼저 돌기 시작해 골반·다리가 따라온다.
- **720 kick**: 셋업에서 수직축으로 2회전(720°)을 만든 뒤 발차기로 마무리한다. 회전 수가 많을수록 이륙 높이·팔 스윙·축 안정이 먼저다.
- **corkscrew**: 뒤공중제비(flip)에 360° 또는 720° 트위스트를 섞은 대각선(기울어진) 축 기술.
  축은 수직이 아니라 몸통을 가로지르는 기울어진 축이며, 착지는 트위스트 방향과 반대로 몸을 열어 푼다.
- 이륙: 마지막 디딤발에서 지면 반력 → 골반 상승 → 팔 스윙이 같은 박자다. 공중에서 회전축을 새로 만들지 않는다.
- 키프레임: `셋업 스텝 → 피벗/축 → 이륙(발이 지면을 떠나는 프레임) → 회전 정점 → 발차기 → 개방 → 착지`.
  이륙 전·후 프레임에 같은 자세가 반복되지 않게 한다.

## 착지·회복 (landing recovery)

- 착지: 발끝→발바닥 순서로 닿고, 무릎과 엉덩이를 굽혀 충격을 흡수한다. 상체는 살짝 숙여 균형을 잡는다.
- 한 발 착지 후 다른 발을 내려오거나, 양발 동시 착지 뒤 무게를 고르게 나눈다. 착지 후 0.2~0.4초 회복 프레임을 둔다.
- **착지 프레임 필수**: 과장 수준과 무관하게 착지가 없으면 공중에 떠 있는 프레임이 이어진다. 착지 후 슬라이드·부유 금지.
- 착지 모멘텀은 다음 동작의 방향을 정한다: 착지한 발의 반대발로 다음 셋업 스텝을 밟거나, 같은 회전 방향을 유지해 다음 기술로 넘긴다.

## 모멘텀 전달·연결 (momentum transfer)

- 연속 기술: `trick 1 착지 → 회전 관성 방향 유지 → 다음 셋업 스텝/피벗 → trick 2 또는 피니시 타격`.
- 회전 방향이 반대로 바뀌면(예: 왼 회전 착지 후 오른 회전) 중간에 셋업 스텝과 팔 스윙 방향 전환 프레임을 넣는다.
- 피니시 타격 연결: 착지 안정 후 다음 타격(주먹·발차기)을 시작한다. 착지 중에 주먹을 뻗으면 축과 무게중심이 무너진다.
- 팔다리는 각 사람이 정확히 2팔 2다리다. 공중 회전 중 팔다리가 복제·분리되지 않게 실루엣을 잠근다.

## 과장 경고·물리 다이얼 (no hard-ban)

- 회전 수·점프 높이·공중 체류 시간이 `realistic` 프리셋의 중력·속도와 어긋나면 lint가 위반 정도를 수치·경고로 보여 준다.
  이는 하드 차단이 아니라 스타일 선택을 돕는 경고다.
- 과장 정도는 `physics preset=cinematic`/`cartoon` 또는 엔티티 `exaggerate=` 값으로 조절한다.
- 경고 대상은 "불가능하니까 금지"가 아니라 "착지·셋업·축 없이 공중만 떠 있으면 프레임이 끊긴다"는 뜻이다.
  과장을 택해도 셋업 스텝·이륙·착지 프레임은 남긴다.

## 운동 사슬·반동

- 회전 발차기: `지지발 박차기 → 골반 회전 → 어깨 회전 → 팔 스윙 → 다리/발꿈치`. 골반이 먼저 돌고 발차기 다리가 마지막에 펴진다.
- 착지: `발끝 접지 → 무릎 굽힘 → 엉덩이 → 몸통`으로 충격을 흡수한다. 무릎을 잠근 채 착지하지 않는다.
- 반동은 질량에 비례한다: 착지·발차기 반동은 내 `mass=`와 회전 속도에 따라 달라진다.
- 팔 스윙이 비대칭이면 회전축이 기울어 착지 방향이 틀어진다. 양팔 스윙 방향을 축과 맞춘다.

## 풋워크·스텝

- 셋업 스텝·피벗·착지 스텝만으로 이동한다. 뛰어서 순간이동하지 않는다.
- 공중 기술 사이의 이동·차선 변경은 `movements`(종류·경로·시각)로 선언한다.
- 이동은 선언된 것만. 선언 없는 교차·등 뒤 이동 금지.

## 타이밍

- 이륙 타이밍: 마지막 디딤발이 지면에 완전히 닿은 뒤 팔 스윙·골반 회전과 함께 뜬다. 발이 먼저 뜨고 다리가 나중에 도는 궤적 금지.
- 발차기 타이밍: 회전 정점 부근에서 다리를 펴 접촉점이 목표 높이에 오게 한다. 피니시 타격은 상대가 가드로 덮는 순간.
- 착지 후 다음 타격 타이밍은 회복 프레임이 끝난 뒤다. 착지하자마자 연타를 넣지 않는다.

## Choreo DSL 예시

현재 파싱 가능한 선언 (근접 거리 0.9m, 카메라는 −z에서 +z를 본다):

```
physics preset=cinematic
lens standard35
camera at(0, 2, -20)
actor T = biped(mass=70, scale=1.0)
actor O = biped(mass=76, scale=1.0)
T at(-0.45, 0, 0)
O at(0.45, 0, 0)
```

실행 가능한 어휘(엔진 지원, 위 선언과 함께 실행 검증됨 — 결투 DSL에는 트릭·발차기 verb가 없어 착지 후 다음 타격·회피(`escape`) 층으로 보인다):

```
T | stance(ready) | punch(target=head, arc=jab, dur=0.14)
O | parry(contact=hand, delay=0.05) | punch(target=torso, arc=cross, dur=0.20)
T | parry(contact=forearm, delay=0.07) | escape(dur=0.35)
O | stance(guard) | punch(target=head, arc=jab, dur=0.15)
T | parry(contact=hand, delay=0.06) | punch(target=head, arc=hook, dur=0.20)
O | parry(contact=forearm, delay=0.08) | escape(dur=0.40)
```

공중 회전 발차기·착지 후 피니시 선언(액션 블로킹 선언, `validate_blocking` passed):

```json
{
  "layout": "diagonal_3q",
  "cast": [
    {"id": "tricker", "faction": "ally", "lane": "center", "at": [-0.8, 0.3], "facing": "outward",
     "silhouette": "white tank top, black wide pants, bare feet", "colors": ["#ECF0F1"]},
    {"id": "opponent", "faction": "enemy", "zone": "midground_center",
     "silhouette": "charcoal hoodie, gray jeans", "colors": ["#2C3E50"]}
  ],
  "actions": [
    {"actor": "tricker", "verb": "kick", "target": "opponent", "range": "melee",
     "contact": {"part": "heel -> jaw", "distance_m": 0.95},
     "causation": {"contact_part": "heel -> jaw", "force_dir": "horizontal across",
                   "collapse": "head snaps sideways, opponent stumbles"}},
    {"actor": "tricker", "verb": "kick", "target": "opponent", "range": "melee",
     "contact": {"part": "instep -> temple", "distance_m": 0.9},
     "causation": {"contact_part": "instep -> temple", "force_dir": "rotational arc from the corkscrew",
                   "collapse": "head whips around, balance lost to the side"}},
    {"actor": "tricker", "verb": "punch", "target": "opponent", "range": "melee",
     "contact": {"part": "fist -> jaw", "distance_m": 0.8},
     "causation": {"contact_part": "fist -> jaw", "force_dir": "backward",
                   "collapse": "head snaps back, feet stumble outward"}}
  ]
}
```

## lint 주의점

- 결투 DSL: `kick`은 `unsupported`로 반환된다 — 공중 회전 발차기·착지 후 피니시는 `action_blocking`의 `kick`·`punch`로 선언한다.
- `blocking_melee_range`: 근접 action은 `contact: {part, distance_m}`가 0.5~1.0m 대역이어야 한다.
- `blocking_physics_causation`: `kick`·`punch`는 넘어짐·밀림 동사라 `[접촉 부위 → 힘 방향 → 붕괴 자세]` 3박자가 필요하다.
- `blocking_move_unannounced`: 공중 기술 사이 이동·차선 변경은 `movements` 선언이 있어야 통과한다.
- `blocking_exaggeration_trigger`: `sparks`, `spinning brass casing`, `bright muzzle flash` 같은 특정 과장 단어는 경고다. 트리킹의 회전 수·높이는 이 목록이 아니라 스타일 다이얼(`cinematic`/`cartoon`, `exaggerate=`)과 프레임 검수로 다룬다 — 하드 차단하지 않는다.
- 셋업 스텝·회전축·이륙·발차기·개방·착지·모멘텀 전달·2팔 2다리는 자동 lint가 아니라 프레임 눈 검수 항목이다.

## 상대 유파 대응

- 태권도 상대: 체임버가 짧고 발이 빠르다. 상대 차기 사거리 밖에서 셋업하고, 착지한 순간을 피니시로 노린다. 같은 박자에 체임버와 회전을 섞지 않는다.
- 카포에라 상대: 낮은 `ginga`·`esquiva`로 내 발차기 궤적을 빠져나간다. 높은 회전은 상대가 낮게 비킨 뒤 빈틈이 생기므로 착지 후 낮은 피니시로 이어 간다.
- 우슈 상대: 큰 원 궤적과 낮은 자세다. 셋업을 읽히지 않게 거리를 두고, 상대 동작이 끝나는 순간에만 공중 피니시.
- 복싱 상대: 가드가 높고 주먹이 빠르다. 주먹 거리에서 셋업을 시작하지 않고, 거리를 만든 뒤 피니시 박자에만 트릭을 쓴다.
