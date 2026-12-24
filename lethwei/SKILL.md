# lethwei — 레트웨이 스킬 (9무기·맨손 팔꿈치·헤드버트)

미얀마 레트웨이(Art of Nine Limbs). 맨손 또는 붕대로 감은 손으로 싸우며, 양손·양팔꿈치·양무릎·양정강이·머리
9개 부위를 모두 무기로 쓴다. 클린치에서 상대 목을 세워 잡고 짧은 팔꿈치·무릎을 꽂고,
머리(헤드버트)가 닿는 포켓 거리(0.5~0.75m)에서 전두부로 턱·코·관자를 받는다.
발바닥 접지를 잃지 않는 낮은 중심과, 타격 뒤 질량에 비례해 되튀는 반동이 기본이다.

자료 주의: 공개된 레트웨이 원리의 추상화다. 실전 효능을 보장하지 않는다.
연출·시뮬레이션용 동작 어휘다. 판정 수치는 Choreo 엔진의 2D 근사와 가정 상수 기반이다.
헤드버트·발차기 구간은 choreo `action_blocking` 선언(`validate_blocking`)으로 검증한다.
`motion-chain/SKILL.md` 공통 잠금을 함께 확인한다.

## 상대 유파와의 구분

- **무에타이 대비**: 무에타이는 8무기(주먹·팔꿈치·무릎·정강이)다. 레트웨이는 머리(헤드버트)가 정식 9번째 무기이고,
  맨손·테이핑으로 싸우며 클린치 안에서 머리와 팔꿈치를 연달아 넣는다.
- **복싱 대비**: 복싱은 하이 가드와 주먹만 쓰고 클린치를 끊는다. 레트웨이는 가드가 조금 열려 있고,
  주먹이 닿지 않는 포켓 거리로 들어와 목덜미를 잡고 팔꿈치·무릎·머리를 쓴다.
- **네덜란드 킥복싱 대비**: 같은 클린치 무릎을 쓰지만, 레트웨이는 주먹→로우킥 피니시보다
  클린치 포켓에서의 팔꿈치·헤드버트 비중이 크다.

## 자세 (맨손·테이핑 가드)

- **테이핑된 손(taped hands)**: 주먹·손목을 붕대로 감는다. 장갑(glove) 소품은 선언하지 않으면 나타나지 않는다.
- 가드: 두 주먹을 턱·눈 높이에 두되, 팔꿈치를 가슴 앞에 세워 상대 주먹이 팔꿈치 뼈에 부딪히게 한다.
- 스탠스: 어깨너비 정도로 발을 벌리고 무게를 양발에 나눠 싣는다. 앞발·뒷발 모두 발바닥 전체로 지면을 잡는다.
- 무게 중심: 허벅지를 낮게 쓰고 상체를 곧게 세운다. 뒤로 젖히거나 발뒤꿈치로만 서지 않는다(grounded balance).
- 목·어깨는 힘을 빼고 턱을 살짝 당긴다. 머리는 언제든 헤드버트를 넣을 수 있게 상대 어깨 높이에 둔다.

## 9무기 궤적

- **주먹(punch)**: 직선 스트레이트·훅. 손가락 관절로 턱·코·몸통을 친다.
- **팔꿈치(elbow)**: 수평 팔꿈치(관자·턱), 수직 팔꿈치(코·이마), 내려찍기 팔꿈치(쇄골). 거리는 0.3~0.6m의 짧은 포켓.
- **무릎(knee)**: 직선 무릎(복부), 대각선 무릎(갈비·허벅지). 클린치에서 상대 목을 당기며 올린다.
- **정강이(kick)**: 로우킥(허벅지·무릎), 미들킥(갈비), 하이킥(머리). 지지발 피벗 + 힙 턴오버.
- **머리(headbutt)**: 전두부 앞헤드버트(턱·코), 위쪽 헤드버트(턱 밑), 측면 헤드버트(관자).
  머리는 목만 꺾어 치지 않고 `발바닥 → 다리 → 골반 → 척추 → 목·머리` 전체로 밀어 넣는다.

## 클린치·포켓 진입 (목덜미 그립 → 팔꿈치·무릎·헤드버트)

- **목덜미 그립**: 양손을 상대 목덜미 뒤로 감고(더블 칼라 타이) 이마를 상대 어깨·가슴에 댄다. 얼굴을 정면으로 맞대지 않는다.
- 오버-언더(한 팔 윗어깨·한 팔 아래 겨드랑이)로 바꿔 상대 몸통을 옆으로 틀어 놓는다.
- **포켓 진입(0.5~0.75m)**: 상대가 목을 아래로 당기거나 레벨을 낮출 때 머리를 넣어 헤드버트, 또는 상대 팔을 잡고 그 위에서 팔꿈치.
- 무릎은 상대 목을 아래로 당기며 올리고, 무릎이 닿는 순간 상대 골반이 뒤로 빠지지 않게 발로 바닥을 판다.
- 짧은 연결: 목덜미 당김 → 헤드버트 → 같은 손으로 팔꿈치 → 무릎. 한 번에 한 부위만 닿고 반동을 받아 다음 무기로 잇는다.
- 빠져나올 때: 상대 목덜미를 손바닥으로 밀치고 한 발 물러서며 팔꿈치 가드를 세운다.

## 방어·응수

- **엘보 블록**: 상대 훅·스트레이트를 팔꿈치 뼈로 받는다. 주먹 가드보다 단단하지만 시야가 좁아지므로 한 손은 턱을 지킨다.
- 로우킥 체크: 앞무릎을 안쪽으로 돌려 정강이로 받고, 받은 발로 바로 로우킥을 돌려준다.
- 바디킥·무릎 방어: 팔꿈치를 복부·갈비에 내리고, 상대 무릎이 올라오면 골반을 뒤로 빼 상대 무릎을 빗나가게 한다.
- 헤드버트 방어: 이마를 상대 이마에 대고(forehead-to-forehead) 거리를 벌리거나, 손바닥으로 상대 이마를 밀어 낸다. 목덜미를 내주면 머리부터 들어온다.
- 클린치 탈출: 상대 목덜미 손을 한 손씩 안쪽에서 쳐내고 사선으로 빠진다.

## 운동 사슬·반동

- 주먹·팔꿈치: `골반(pelvis) → 어깨(shoulders) → 팔(arm) → 주먹/팔꿈치`. 팔꿈치는 팔만 움직이지 않고 골반·어깨 회전으로 밀어 넣는다.
- 무릎: `지지발 → 골반 → 상체(목 당김) → 무릎`. 상대를 끌어당기는 손과 무릎이 같은 박자다.
- 헤드버트: `발바닥 접지 → 다리 → 골반 → 척추 → 목·머리`. 목만 스냅하면 머리가 몸통에서 떨어진 것처럼 보인다.
- **접지·반동**: 맨발/가벼운 신발로 바닥을 잡고, 타격 후 상대 질량에 비례해 뒤로 밀리거나 되튄다.
- 클린치 접촉은 뼈와 뼈가 맞닿는 짧은 거리다. 프레임마다 각 사람이 정확히 2팔 2다리이며 추가 팔다리를 만들지 않는다.

## 풋워크

- 걷는 압박(walking pressure): 짧은 스텝으로 상대 출구를 잘라 들어간다. 큰 점프·뛰어들기 금지.
- 앞발로 거리를 만들고 뒷발이 따라온다. 클린치에서 빠질 때는 사선 45°.
- 이동은 선언된 것만(`movements`). 선언 없는 교차·등 뒤 이동 금지.

## 타이밍

- 상대가 레벨을 낮추거나 숙이는 순간이 헤드버트 타이밍이다.
- 상대 주먹을 회수하는 순간이 팔꿈치, 목을 당기는 순간이 무릎이다.
- 클린치에서 상대가 목덜미를 잡으러 올 때 이마를 어깨에 대고 머리를 먼저 넣는다.
- 한 번 치면 바로 가드·클린치로 회수한다. 같은 부위 연타는 궤적 겹침으로 잡힌다.

## Choreo DSL 예시

현재 파싱 가능한 선언 (근접 거리 0.9m, 카메라는 −z에서 +z를 본다):

```
physics preset=realistic
lens standard35
camera at(0, 2, -20)
actor L = biped(mass=78, scale=1.0)
actor O = biped(mass=82, scale=1.0)
L at(-0.45, 0, 0)
O at(0.45, 0, 0)
```

실행 가능한 어휘(엔진 지원, 위 선언과 함께 실행 검증됨):

```
L | stance(guard) | elbow(target=head, step=0.25, dur=0.18)
O | parry(contact=forearm, delay=0.06) | punch(target=head, arc=jab, dur=0.14)
L | parry(contact=hand, delay=0.05) | clinch()
L | knee(target=torso, step=0.30, dur=0.20)
O | parry(contact=hand, delay=0.05) | escape(dur=0.40)
```

헤드버트·팔꿈치·무릎·발차기 선언(액션 블로킹 선언, `validate_blocking` passed):

```json
{
  "layout": "diagonal_3q",
  "cast": [
    {"id": "lethwei", "faction": "ally", "lane": "center", "at": [-0.5, 0.2], "facing": "outward",
     "silhouette": "bare torso, taped hands and wrists, red fight shorts", "colors": ["#B03A2E"]},
    {"id": "opponent", "faction": "enemy", "zone": "foreground_center",
     "silhouette": "black long-sleeve shirt, dark gray pants", "colors": ["#1C1F26"]}
  ],
  "actions": [
    {"actor": "lethwei", "verb": "punch", "target": "opponent", "range": "melee",
     "contact": {"part": "taped fist -> jaw", "distance_m": 0.75},
     "causation": {"contact_part": "taped fist -> jaw", "force_dir": "backward and slightly up",
                   "collapse": "head snaps back, guard drops for a beat"}},
    {"actor": "lethwei", "verb": "clinch", "target": "opponent", "range": "melee",
     "contact": {"part": "both hands -> back of the neck", "distance_m": 0.55}},
    {"actor": "lethwei", "verb": "headbutt", "target": "opponent", "range": "melee",
     "contact": {"part": "forehead -> jaw", "distance_m": 0.55},
     "causation": {"contact_part": "forehead -> jaw", "force_dir": "upward and forward",
                   "collapse": "head snaps back, knees buckle slightly"}},
    {"actor": "lethwei", "verb": "elbow", "target": "opponent", "range": "melee",
     "contact": {"part": "horizontal elbow -> temple", "distance_m": 0.55},
     "causation": {"contact_part": "horizontal elbow -> temple", "force_dir": "across and forward",
                   "collapse": "head turns away, torso folds to the side"}},
    {"actor": "lethwei", "verb": "knee", "target": "opponent", "range": "melee",
     "contact": {"part": "rear knee -> ribs", "distance_m": 0.55},
     "causation": {"contact_part": "rear knee -> ribs", "force_dir": "upward and forward",
                   "collapse": "torso folds over the knee"}},
    {"actor": "lethwei", "verb": "kick", "target": "opponent", "range": "melee",
     "contact": {"part": "shin -> thigh", "distance_m": 0.9},
     "causation": {"contact_part": "shin -> thigh", "force_dir": "across and down",
                   "collapse": "leg buckles inward, stance narrows"}}
  ]
}
```

## lint 주의점

- 결투 DSL: `headbutt`·`kick`은 `unsupported`로 반환된다 — 헤드버트·발차기는 `action_blocking`으로 선언한다.
- `blocking_melee_range`: 근접 action은 `contact: {part, distance_m}`가 0.5~1.0m 대역이어야 한다. 헤드버트는 0.55m 포켓.
- `blocking_physics_causation`: `punch`·`elbow`·`knee`·`kick`은 넘어짐·밀림 동사라 `[접촉 부위 → 힘 방향 → 붕괴 자세]` 3박자가 필요하다(`headbutt`도 같은 3박자로 적어 두면 일관된다).
- `blocking_offhand_unpinned`: `clinch`·`grapple`은 대상 이름과 0.5~1.0m 접촉 거리가 있어야 통과한다.
- 리치: 결투 DSL `elbow` 0.50m·`knee` 0.65m는 간격 0.9m에서 `step=` 진입이 필요하다. 같은 손 연속 타격은 회복 간격(0.15s)에 걸린다.
- 무기 소환 금지: `prop`·`attach`가 없는 장면에서 장갑·칼·총이 손에 나타나지 않는다. 손은 테이핑된 맨손으로 유지된다.
- 목–머리 연속성·2팔 2다리·낮은 중심·질량 비례 반동은 자동 lint가 아니라 프레임 눈 검수 항목이다.

## 상대 유파 대응

- 복싱 상대: 하이 가드 뒤에 머물며 주먹 연타를 친다. 엘보 블록으로 훅을 받고 포켓으로 파고들어 헤드버트·팔꿈치.
- 네덜란드 킥복싱 상대: 로우킥 피니시 전에 가드가 올라간다. 체크 후 클린치로 들어가 목을 당기고 무릎.
- 태권도 상대: 긴 발차기를 잡거나 피해 들어간다. 차기가 끝나는 착지 순간이 클린치·팔꿈치 타이밍이다.
- 주짓수 상대: 레벨 체인지로 다리를 잡으러 온다. 목덜미를 내주지 않고 이마를 어깨에 대며 무릎·헤드버트로 끊는다.
- 유도 상대: 소매·깃 그립으로 들어온다. 손을 늘어뜨리지 말고 팔꿈치 가드로 그립을 끊은 뒤 포켓에서 팔꿈치.
