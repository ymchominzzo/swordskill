# capoeira — 카포에라 스킬 (징가 스웨이·회피 아크·회전 발차기)

아프리카-브라질 뿌리의 무술·춤. `ginga`(좌우로 계속 흔들리는 삼각 스텝)를 베이스로,
`esquiva`·`negativa` 같은 낮은 회피 아크로 상대 공격을 비킨 뒤
`meia lua de compasso`(한 손 짚고 몸을 뒤집어 도는 발차기)·`armada`(지지발 회전 뒤꿈치 발차기) 같은
회전 발차기를 잇는다. `au`(옆돌기)·`macaco` 같은 아크로바틱은 징가·회피의 모멘텀에 연결해서만 나오고,
랜덤한 공중제비로 끼워 넣지 않는다.

자료 주의: 공개된 카포에라 기본 원리의 추상화다. 실전 효능을 보장하지 않는다.
연출·시뮬레이션용 동작 어휘다. 판정 수치는 Choreo 엔진의 2D 근사와 가정 상수 기반이다.
발차기·아크로바틱 구간은 choreo `action_blocking` 선언(`validate_blocking`)으로 검증한다.
`motion-chain/SKILL.md` 공통 잠금을 함께 확인한다.

## 상대 유파와의 구분

- **태권도 대비**: 태권도는 체임버–익스텐드–리체임버의 정지 자세와 경기 규칙이 중심이다. 카포에라는 정지 자세 없이
  리듬에 맞춘 연속 스웨이, 낮은 회피, 손을 바닥에 짚는 역상 회전 발차기가 중심이다.
- **우슈 대비**: 우슈는 낮은 자세와 원형 궤적 권·장이지만 동작마다 정지·고정이 분명하다. 카포에라는 멈추지 않고
  징가로 돌아오는 연속 흐름과 `malícia`(속임·타이밍 흔들기)가 핵심이다.
- **주짓수·그래플링 대비**: 카포에라는 바닥에서 얽히지 않는다. 손짚기는 회전·회피를 위한 짧은 지지이고,
  상대와 바닥에서 팔다리가 뒤엉키는 구도로 가지 않는다.

## 자세 (ginga — 계속 흔들리는 베이스)

- `ginga`: 발을 어깨너비보다 넓게 벌리고 한 발은 앞, 한 발은 뒤에 둔다. 무릎을 굽히고 체중을 앞발↔뒷발로 계속 옮긴다.
- 상체는 좌우로 자연스럽게 흔들리고, 양손은 가슴·턱 앞에 열어 균형과 가드 역할을 한다.
- 몸을 정면에 고정하지 않는다. 상대와의 거리는 징가 스텝으로 조절한다.
- 리듬(베림바우·아타바키)에 맞춰 움직임의 속도가 정해진다. `tempo bpm=`으로 기준 박자를 선언할 수 있다.

## 징가 스웨이 (ginga cycle)

- 3박자 스웨이: 뒷발→앞발→뒷발로 체중이 이동하면서 골반과 어깨가 같은 방향으로 흐른다.
- 기술의 시작과 끝은 항상 징가다: 회피·발차기·아크로바틱 뒤에는 같은 박자로 징가에 복귀한다.
- 상대가 뻣뻣하게 서 있는 순간이 징가의 리듬이 흔들리는 타이밍이며, 그때 회전 발차기가 들어간다.

## 회피 아크 (esquiva / negativa)

- **esquiva**: 상대 공격 궤적 밖으로 사선으로 낮게 숙으며 피한다. 한 손은 바닥 근처, 다른 손은 턱·가슴을 지킨다.
  머리만 꺾지 않고 골반과 무릎을 함께 낮춘다.
- **negativa**: 한 다리를 굽혀 앉아 다른 다리를 뻗고 한 손을 바닥에 짚는 낮은 자세. 상대 직권·로우킥을 비키며 반대발로 차거나 일어난다.
- **rolê**: 몸을 낮게 돌려 상대 등 뒤·옆으로 빠지며 일어난다. 선언된 이동(`movements`)으로만 한다.
- 회피 후에는 곧바로 징가로 복귀한다. 낮은 자세에서 오래 멈추지 않는다.

## 회전 발차기

- **meia lua de compasso**: 한 손바닥을 바닥에 짚고 몸을 수평에 가깝게 뒤집어 다리를 크게 휘둘러 발꿈치·발등으로 머리·몸통을 친다.
  지지 손과 지지발 위치를 고정하고, 회전 후 징가로 착지한다.
- **armada**: 지지발 앞꿈치 피벗으로 몸을 돌리며 뒤꿈치로 수평 원호를 그린다. 상체가 먼저 돌고 다리가 뒤따르지 않게, 골반 회전이 축이다.
- **queixada**: 바깥쪽에서 안쪽으로 교차하는 아크 발차기.
- **martelo**: 무릎을 튕기듯 스냅하는 발차기.
- **bênção**: 발바닥으로 상대 골반·배를 밀어내는 앞차기.
- **pisão**: 발바닥·발꿈치로 내려 밟는 스탬프.
- **cabeçada**: 징가의 낮은 자세에서 전두부로 턱·코를 받는 머리 타격. 목만 꺾지 않고 몸통과 함께 밀어 넣는다.
- 모든 발차기에는 지지발·회전축·착지 프레임이 있어야 한다. 발이 공중에 뜬 채 끝나는 프레임을 만들지 않는다.

## 아크로바틱 전이 (모멘텀 연결)

- **au(옆돌기)**: 두 손을 바닥에 짚고 다리를 벌려 교차하며 옆으로 넘어간다. 착지는 한 발씩, 무릎을 굽혀 흡수한다.
- **macaco(백핸드 카트휠)**: 뒤로 한 손을 짚고 다리를 넘겨 일어난다.
- 아크로바틱은 징가·esquiva·negativa의 이동 방향·모멘텀을 이어받을 때만 쓴다.
  회전 방향이 갑자기 바뀌면 셋업 스텝이나 손짚기를 먼저 넣는다.
- 회전축·손짚기·착지가 한 세트다. 셋업 없는 랜덤 플립, 공중에서만 회전을 시작하는 프레임은 경고 대상이다.
- 높이·회전 수가 물리 프리셋을 넘으면 lint가 수치를 경고한다(하드 차단 아님). 스타일 다이얼(`physics preset=cinematic`/`cartoon`, `exaggerate=`)로 조절한다.

## 운동 사슬·반동

- 발차기: `골반(pelvis) → 몸통(core) → 힙(hip) → 다리 → 발꿈치/발등`. 골반이 먼저 돌고 다리가 마지막에 도달한다.
- 손짚기: `어깨 → 팔 → 손바닥`으로 짧게 체중을 받치고, 회전 후 즉시 떼어 징가로 돌아온다.
- 착지: `발끝 → 발바닥 → 무릎 굽힘 → 엉덩이 → 몸통`으로 충격을 흡수한다. 무릎을 잠근 채 착지하지 않는다.
- 반동은 질량에 비례한다: 무거운 상대를 차면 내 회전도 크게 되돌아오므로 지지발을 단단히 잡는다.

## 풋워크·리듬

- 징가 삼각 스텝과 피벗이 기본이다. 점프로 순간이동하지 않는다.
- 이동은 선언된 것만(`movements`). 회피·각도 이동은 `lane_change` 등으로 경로·시각을 적는다.
- 같은 박자를 반복하다가 빠름–느림을 바꿔(`malícia`) 상대 타이밍을 흔든다.

## 타이밍

- 상대가 뻣뻣하게 서거나 주먹을 뻗는 순간이 회전 발차기·esquiva 타이밍이다.
- 상대가 앞발을 내딛는 순간이 negativa로 낮게 파고들어 반대발로 차는 타이밍이다.
- 발차기 후에는 반드시 징가 복귀. 연속 발차기 사이에 착지·축 이동 프레임을 넣는다.

## Choreo DSL 예시

현재 파싱 가능한 선언 (근접 거리 0.9m, 카메라는 −z에서 +z를 본다):

```
physics preset=realistic
lens standard35
camera at(0, 2, -20)
actor C = biped(mass=72, scale=1.0)
actor O = biped(mass=76, scale=1.0)
C at(-0.45, 0, 0)
O at(0.45, 0, 0)
```

실행 가능한 어휘(엔진 지원, 위 선언과 함께 실행 검증됨 — 결투 DSL에는 발차기·아크로바틱 verb가 없어 손 보조 타격·회피(`escape`)로 표현한다):

```
C | stance(ginga) | punch(target=head, arc=hook, dur=0.18, hand=left)
O | parry(contact=hand, delay=0.06) | punch(target=torso, arc=cross, dur=0.20, hand=right)
C | parry(contact=forearm, delay=0.08) | escape(dur=0.30)
O | stance(guard) | punch(target=head, arc=jab, dur=0.15, hand=left)
C | parry(contact=hand, delay=0.06) | punch(target=torso, arc=hook, dur=0.16, hand=right)
O | parry(contact=forearm, delay=0.07) | escape(dur=0.40)
```

회전 발차기·머리 타격·회피 이동 선언(액션 블로킹 선언, `validate_blocking` passed):

```json
{
  "layout": "diagonal_3q",
  "cast": [
    {"id": "capoeira", "faction": "ally", "lane": "center", "at": [-0.6, 0.2], "facing": "outward",
     "silhouette": "white loose pants, yellow sleeveless shirt, green sash", "colors": ["#F4D03F"]},
    {"id": "opponent", "faction": "enemy", "zone": "foreground_center",
     "silhouette": "dark navy hoodie, black shorts", "colors": ["#1B2631"]}
  ],
  "actions": [
    {"actor": "capoeira", "verb": "kick", "target": "opponent", "range": "melee",
     "contact": {"part": "heel -> temple", "distance_m": 0.95},
     "causation": {"contact_part": "heel -> temple", "force_dir": "horizontal arc as the body rotates upside down",
                   "collapse": "head snaps sideways, the attacker continues rotation and lands in ginga"}},
    {"actor": "capoeira", "verb": "kick", "target": "opponent", "range": "melee",
     "contact": {"part": "heel -> jaw", "distance_m": 0.9},
     "causation": {"contact_part": "heel -> jaw", "force_dir": "horizontal across",
                   "collapse": "head turns sharply, balance lost to the side"}},
    {"actor": "capoeira", "verb": "kick", "target": "opponent", "range": "melee",
     "contact": {"part": "sole -> sternum", "distance_m": 0.85},
     "causation": {"contact_part": "sole -> sternum", "force_dir": "straight forward and up",
                   "collapse": "chest pushed back, stumbles backward"}},
    {"actor": "capoeira", "verb": "headbutt", "target": "opponent", "range": "melee",
     "contact": {"part": "forehead -> jaw", "distance_m": 0.55},
     "causation": {"contact_part": "forehead -> jaw", "force_dir": "upward and forward",
                   "collapse": "head snaps back, stance breaks"}}
  ],
  "movements": [
    {"actor": "capoeira", "kind": "lane_change", "from": "center", "to": "right",
     "t_start": 1.2, "t_end": 1.6, "path": "esquiva diagonal step to the outside line"}
  ]
}
```

## lint 주의점

- 결투 DSL: `kick`은 `unsupported`로 반환된다 — 회전 발차기는 `action_blocking`의 `kick`으로 선언한다.
- `blocking_melee_range`: 근접 action은 `contact: {part, distance_m}`가 0.5~1.0m 대역이어야 한다.
- `blocking_physics_causation`: `kick`은 넘어짐·밀림 동사라 `[접촉 부위 → 힘 방향 → 붕괴 자세]` 3박자가 필요하다.
- `blocking_move_unannounced`: esquiva·rolê 같은 이동은 `movements`(종류·경로·시각) 선언이 있어야 통과한다.
- `blocking_faction_contrast`: 아군·적군 실루엣·색이 겹치면 오류다.
- 리치: 결투 DSL `punch`는 0.75m 고정, 간격 0.9m에서만 들어간다. 같은 손 연속 타격은 회복 간격(0.15s)에 걸린다.
- 징가 연속성·손짚기 위치·착지 프레임·아크로바틱 모멘텀 연결·2팔 2다리는 자동 lint가 아니라 프레임 눈 검수 항목이다.

## 상대 유파 대응

- 태권도 상대: 체임버가 길고 정지 자세가 분명하다. 징가로 리듬을 흔들고 체임버 순간에 낮게 파고들어 회전 발차기.
- 복싱 상대: 하이 가드·주먹 연타가 빠르다. `negativa`로 낮게 비켜 팔이 닿지 않게 하고, 일어나며 `armada`.
- 우슈 상대: 넓은 원 궤적과 낮은 자세. 상대 원이 완성되기 전에 징가 스웨이로 빠지고 반대 아크로 답한다.
- 마샬아츠 트리킹 상대: 공중 회전이 화려하다. 착지 순간을 노려 낮은 `esquiva` 뒤 `bênção`로 거리를 끊는다.
- 주짓수 상대: 다리를 잡으러 온다. 바닥으로 끌려들지 말고 `esquiva`·`negativa`로 빠져 일어나 징가를 유지한다.
