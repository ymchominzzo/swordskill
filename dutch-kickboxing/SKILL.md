# dutch-kickboxing — 네덜란드 킥복싱 스킬 (타이트 가드·전진 압박·로우킥 피니시)

복싱의 하이 가드·주먹 연타에 무에타이식 하드 로우킥과 클린치 무릎을 붙인 전진 압박 유파.
주먹은 가드 사이로 계속 밀어 넣고, 콤보의 끝은 반대쪽 발의 단단한 로우킥(`hook→low kick`,
`cross→hook→low kick`)이나 클린치 무릎이 맡는다. 발차기는 태권도처럼 길게 뻗지 않고
주먹이 닿는 거리(0.8~1.0m)에서 콤보 마무리로만 나온다.

자료 주의: 공개된 네덜란드 킥복싱 기본 원리의 추상화다. 실전 효능을 보장하지 않는다.
연출·시뮬레이션용 동작 어휘다. 판정 수치는 Choreo 엔진의 2D 근사와 가정 상수 기반이다.
결투 DSL에는 발차기 verb가 없다. 로우킥·무릎 구간은 choreo `action_blocking`의 `kick`·`knee` 선언으로 검증한다.
`motion-chain/SKILL.md` 공통 잠금을 함께 확인한다.

## 상대 유파와의 구분

- **복싱 대비**: 복싱은 두 주먹만으로 얼굴·몸통을 친다. 네덜란드 킥복싱은 같은 하이 가드 복싱을 쓰되
  콤보 끝에 로우킥·바디킥·클린치 무릎이 들어간다. 주먹 콤보 뒤에 발차기를 생략하면 복싱과 구분되지 않는다.
- **태권도 대비**: 태권도는 체임버–익스텐드–리체임버의 긴 사거리 발차기다. 여기는 발을 체임버로 높이 들지 않고
  지지발 피벗과 힙 턴오버로 정강이를 옆구리·허벅지에 꽂는 짧은 로우킥이 중심이다.
- **무에타이/레트웨이 대비**: 목덜미 클린치와 무릎은 빌려 오지만, 팔꿈치·헤드버트보다 주먹 연타→로우킥 피니시의
  비중이 크다. 클린치에 오래 머물기보다 무릎 한두 번 뒤 다시 주먹 거리로 나온다.

## 자세 (하이 타이트 가드)

- 하이 가드(high tight guard): 두 주먹을 눈·관자 높이에 붙이고 팔꿈치를 안으로 조여 갈비를 가린다. 턱을 어깨에 묻힌다.
- 스탠스: 어깨너비보다 약간 좁게, 앞발이 반 발 앞. 체중은 양발에 고르게 또는 살짝 앞발에 싣는다(전진 압박을 위해 뒤로 앉지 않는다).
- 가드 사이 빈틈을 만들지 않는다: 주먹 하나가 나갈 때 다른 주먹은 턱 옆에 남는다.
- 상체는 살짝 비스듬히 두어 정면을 줄이고, 시선은 상대 턱·가슴을 향한다.

## 공격 궤적 (주먹 연타 → 반대쪽 로우킥)

- 잽–크로스–훅: 잽으로 가드를 열고 크로스로 중앙을 밀고 훅으로 옆면을 친다. 양손을 번갈아 쓴다.
- **반대쪽 로우킥 피니시**: 마지막 주먹이 나간 쪽의 반대 발로 상대 앞허벅지·무릎 옆을 정강이로 친다.
  - `hook→low kick`: 왼 훅 뒤 오른발 로우킥.
  - `cross→hook→low kick`: 오른 크로스 → 왼 훅 → 오른발 로우킥.
  - 상대가 주먹 연타에 상단 가드를 올린 순간이 로우킥 타이밍이다.
- 로우킥 궤적: 지지발 앞꿈치를 바깥으로 피벗하고 골반을 회전(힙 턴오버)해 정강이 뼈로 수평·하향 원호를 그린다.
  발등이 아니라 정강이로 맞힌다. 차고 나면 같은 경로로 다리를 회수해 가드를 세운다.
- 바디 킥·앞차기: 상대가 전진할 때 앞발 또는 뒷발 앞차기(push kick)로 거리를 끊거나, 미들 킥으로 갈비를 노린다.
- 클린치 무릎: 더블 칼라 타이(양손 목덜미)나 언더훅에서 상대 골반을 앞쪽으로 끌어당기며 대각선 무릎을 복부·갈비에 넣는다.
  짧은 팔꿈치를 섞더라도 클린치 안에서만 쓴다.

## 클린치·무릎 진입

- 진입: 주먹 콤보 뒤 상대가 가드를 올리면 앞발로 파고들어 양손을 상대 목덜미 뒤로 감는다(더블 칼라 타이).
- 자세: 이마를 상대 어깨·가슴에 대고 머리를 정면으로 맞부딪히지 않는다. 팔꿈치를 안으로 조여 상대 팔을 가둔다.
- 무릎: 지지발 피벗 + 골반을 앞으로 민다. 상대 목을 아래로 당길 때 무릎이 올라간다.
- 탈출: 상대가 목덜미를 감으면 손을 안쪽에서 쳐내며 한 발 물러나 로우킥 거리로 돌아온다.

## 방어·응수

- 하이 가드·쉘: 훅은 주먹과 전완으로 막고(쉘), 몸통 타격은 팔꿈치를 안으로 붙여 막는다.
- 로우킥 체크(check): 앞무릎을 안쪽으로 돌려 정강이를 세워 상대 정강이를 받는다. 받은 뒤 바로 같은 발로 로우킥을 돌려준다.
- 바디 킥 캐치: 상대 미들 킥을 팔꿈치·전완으로 받거나 잡고 앞발로 밀어낸다.
- 위빙·슬리핑: 머리는 턱 고정한 채 골반과 허벅지를 낮춰 상대 훅을 흘리고, 흘린 뒤 반대쪽 로우킥으로 이어 간다.
- 막기만 하지 않는다: 상대 콤보가 끝나는 순간이 잡–크로스 또는 로우킥 반격 타이밍이다.

## 운동 사슬·반동

- 주먹: `골반(pelvis) → 어깨(shoulders) → 팔(arm) → 주먹(fist)` 순서로 회전을 전달한다. 임팩트 순간 팔꿈치가 접히지 않는다.
- 로우킥: `지지발 피벗 → 골반 회전(hip turnover) → 힙(hip) → 정강이(shin) → 허벅지 접촉점`. 다리만 휘두르면 가벼운 궤적이 된다.
- 무릎: `지지발 → 골반 → 상체(목 당김) → 무릎` 순서. 상대를 끌어당기는 힘과 무릎이 같은 박자다.
- **스냅 반동**: 주먹은 임팩트 후 같은 경로로 가드에 복귀하고, 로우킥은 정강이를 같은 경로로 회수한다.
- 반동은 질량에 비례한다: 경량 선수의 로우킥에도 중량 상대는 덜 밀리고, 중량 선수의 주먹은 경량 상대를 더 크게 밀어낸다.

## 풋워크

- 전진 압박: 앞발로 짧게 끊어 들어가고 뒷발이 따라온다(발이 벌어지지 않게). 상대 출구를 사선 45°로 잘라낸다(cut-off).
- 후퇴는 앞발이 먼저가 아니라 뒷발이 먼저다. 후퇴 중에도 가드를 내리지 않는다.
- 이동은 선언된 것만(`movements`). 선언 없는 교차·등 뒤 이동·순간이동 금지.

## 타이밍

- 상대가 앞발을 내딛는 순간이 잽·로우킥 타이밍이다.
- 주먹 콤보 마지막 타에 상대 가드가 상단으로 올라가는 순간 로우킥을 꽂는다.
- 상대가 클린치로 숙일 때 무릎이 먼저 나온다. 상대가 로우킥을 차는 중이면 체크 후 반대 로우킥.
- 한 콤보 뒤에는 가드 복귀. 연타 사이에 턱이 열리지 않는다.

## Choreo DSL 예시

현재 파싱 가능한 선언 (근접 거리 0.9m, 카메라는 −z에서 +z를 본다):

```
physics preset=realistic
lens standard35
camera at(0, 2, -20)
actor D = biped(mass=76, scale=1.0)
actor O = biped(mass=80, scale=1.0)
D at(-0.45, 0, 0)
O at(0.45, 0, 0)
```

실행 가능한 어휘(엔진 지원, 위 선언과 함께 실행 검증됨):

```
D | stance(high_guard) | punch(target=head, arc=jab, dur=0.14, hand=left)
O | parry(contact=hand, delay=0.05) | punch(target=torso, arc=cross, dur=0.20, hand=right)
D | parry(contact=forearm, delay=0.07) | punch(target=head, arc=cross, dur=0.16, hand=right)
O | parry(contact=forearm, delay=0.08)
D | punch(target=head, arc=hook, dur=0.18, hand=left)
O | parry(contact=hand, delay=0.08) | escape(dur=0.40)
```

로우킥 피니시·클린치 무릎 선언(액션 블로킹 선언, `validate_blocking` passed):

```json
{
  "layout": "diagonal_3q",
  "cast": [
    {"id": "dutch", "faction": "ally", "lane": "center", "at": [-0.5, 0.2], "facing": "outward",
     "silhouette": "red tank top, black shorts, white shin guards", "colors": ["#C0392B"]},
    {"id": "opponent", "faction": "enemy", "zone": "foreground_center",
     "silhouette": "charcoal hoodie, gray pants", "colors": ["#22252B"]}
  ],
  "actions": [
    {"actor": "dutch", "verb": "punch", "target": "opponent", "range": "melee",
     "contact": {"part": "lead fist -> chin", "distance_m": 0.8},
     "causation": {"contact_part": "lead fist -> chin", "force_dir": "backward and slightly up",
                   "collapse": "head snaps back, guard rises"}},
    {"actor": "dutch", "verb": "punch", "target": "opponent", "range": "melee",
     "contact": {"part": "rear hook -> temple", "distance_m": 0.75},
     "causation": {"contact_part": "rear hook -> temple", "force_dir": "across and slightly down",
                   "collapse": "head turns away, weight shifts to the lead leg"}},
    {"actor": "dutch", "verb": "kick", "target": "opponent", "range": "melee",
     "contact": {"part": "rear shin -> lead thigh", "distance_m": 0.9},
     "causation": {"contact_part": "rear shin -> lead thigh", "force_dir": "across and down",
                   "collapse": "lead leg buckles inward, stance narrows"}},
    {"actor": "dutch", "verb": "clinch", "target": "opponent", "range": "melee",
     "contact": {"part": "both hands -> back of the neck", "distance_m": 0.6}},
    {"actor": "dutch", "verb": "knee", "target": "opponent", "range": "melee",
     "contact": {"part": "rear knee -> ribs", "distance_m": 0.55},
     "causation": {"contact_part": "rear knee -> ribs", "force_dir": "upward and forward",
                   "collapse": "torso folds over the knee"}}
  ]
}
```

## lint 주의점

- 결투 DSL: `kick`은 `unsupported`로 반환된다 — 로우킥·무릎은 `action_blocking`의 `kick`·`knee`로 선언한다.
- `blocking_melee_range`: 근접 action은 `contact: {part, distance_m}`가 0.5~1.0m 대역이어야 한다.
- `blocking_physics_causation`: `punch`·`kick`·`knee`는 넘어짐·밀림 동사라 `[접촉 부위 → 힘 방향 → 붕괴 자세]` 3박자가 필요하다.
- `blocking_offhand_unpinned`: `clinch`·`grapple`은 대상 이름과 0.5~1.0m 접촉 거리가 있어야 통과한다(허공 잡기 금지).
- `blocking_faction_contrast`: 아군·적군 실루엣·색이 겹치면 오류다.
- 리치: 결투 DSL `punch`는 0.75m 고정, 간격 0.9m에서만 들어간다. 같은 손 연속 타격은 회복 간격(0.15s)에 걸리므로 양손을 번갈아 선언한다.
- 접촉 지점: 방어는 `contact=hand`(0.30)·`forearm`(0.45)가 안전하다. `tip`은 경고·관통 대상이다.
- 반대쪽 로우킥 피니시·가드 복귀·지지발 피벗·클린치 무릎 순서는 자동 lint가 아니라 프레임 눈 검수 항목이다.

## 상대 유파 대응

- 복싱 상대: 상단 가드가 높고 연타가 빠르다. 잽–크로스로 가드를 세운 뒤 로우킥으로 다리를 깎는다.
- 태권도 상대: 발차기 사거리가 길다. 사선 스텝으로 안쪽에 파고들어 주먹 거리에서 압박하고, 상대 차기 전에 로우킥을 먼저 넣는다.
- 절권도 상대: 스톱킥·손끝 찌르기로 진입을 끊는다. 리드 발을 체크하고 사선으로 빠져 로우킥 거리를 다시 잡는다.
- 레트웨이 상대: 클린치 팔꿈치·헤드버트가 위협이다. 클린치에 오래 머물지 말고 무릎 뒤 즉시 주먹 거리로 나온다.
- 유도 상대: 그립을 잡으러 들어온다. 원투로 거리를 끊고, 잡히면 로우킥 대신 손 풀고 사선 이탈.
