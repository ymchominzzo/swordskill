# pencak-silat — 펜칵 실라트 스킬 (저자세·각도 진입·쓸기 테이크다운)

인도네시아·말레이시아 펜칵 실라트. 낮은 `sikap pasang`(준비 자세)과 8방향 `langkah`(각도 스텝)로
상대 옆·안쪽 각도로 파고들어 팔을 잡아 고정(`kontrol`)하고, 손바닥 `tampar`·짧은 팔꿈치 `sikut`·
무릎·낮은 발차기(`tendangan sabit`)를 넣은 뒤 `sapu`(쓸기)로 균형을 걷어내 넘어뜨린다.
빈손이 기본이며, 단검·카람빗 한 자루를 쓸 때는 같은 손·팔꿈치 궤적을 짧은 칼끝 선으로 전이한다.

자료 주의: 계보별 편차가 크다. 아래는 공개된 펜칵 실라트 공통 원리의 추상화다. 실전 효능을 보장하지 않는다.
연출·시뮬레이션용 동작 어휘다. 판정 수치는 Choreo 엔진의 2D 근사와 가정 상수 기반이다.
발차기·쓸기·넘어뜨리기 구간은 choreo `action_blocking` 선언(`validate_blocking`)으로 검증한다.
`motion-chain/SKILL.md` 공통 잠금을 함께 확인한다.

## 상대 유파와의 구분

- **영춘권(wing-chun) 대비**: 영춘권은 좁은 중심선 가드·삼각보·양손 연쇄직권·치사오 교착이다.
  실라트는 발을 넓게 벌린 낮은 자세, 45°/90° 사선(`langkah`) 진입, 손바닥·팔꿈치·쓸기 중심이다.
- **칼리 쌍무기(kali-dual) 대비**: 칼리는 쌍단검·쌍막대의 양손 흐름이다. 실라트는 빈손 저자세가 기본이고,
  무기를 쓸 때도 한 자루(단검·카람빗)만 손 궤적에 얹는다. 두 자루를 동시에 흐르게 하지 않는다.

## 자세 (sikap pasang — 낮은 사선 준비 자세)

- 발을 어깨너비보다 넓게 벌리고 무릎을 굽혀 체중을 낮춘다. 앞발·뒷발을 사선으로 두고 몸을 45° 틀어 정면을 줄인다.
- 한 손(리드)은 눈·턱 앞에 열어 들고, 다른 손은 명치·배 앞에서 상대 팔을 받을 준비를 한다. 손바닥은 펴 둔다.
- 시선은 상대 어깨·가슴 중앙에 두고, 체중은 앞발에 조금 더 싣되 언제든 뒷발로 옮길 수 있게 한다.
- 어깨 힘을 빼고 팔꿈치를 몸 가까이 둔다. 낮은 자세를 유지한 채 중심선을 비켜 상대 직선 공격을 피한다.

## 스텝·각도 (langkah — 8방향 사선 스텝)

- `langkah`는 앞·뒤·좌·우와 45° 사선 8방향으로 발을 옮기는 각도 스텝이다.
- 앞발을 사선 밖으로 내디디고 뒷발이 각도를 따라가 몸 전체가 상대 측면·안쪽 면을 향하게 한다.
- 지지발 앞꿈치 피벗으로 몸을 틀며, 발을 교차하거나 등 뒤로 돌지 않는다. 점프·순간이동 금지.
- 이동은 선언된 것만(`movements`). 선언 없는 각도 전환·교차는 lint 대상이다.

## 공격 궤적

- **손바닥 타격(tampar)**: 손가락을 편 손바닥으로 상대 귀·턱 옆을 옆에서 안쪽으로 친다.
- **짧은 팔꿈치(sikut)**: 수평 팔꿈치(관자·턱), 상향 팔꿈치(턱 밑). 거리는 0.3~0.6m.
- **무릎(knee)**: 클린치나 트래핑 후 상대 허벅지·복부·갈비.
- **낮은 발차기(tendangan sabit)**: 정강이·발등으로 상대 무릎·허벅지·옆구리를 낮게 옆으로 차는 사인(sickle) 궤적.
- **앞차기(tendangan lurus)**: 발바닥으로 상대 골반·배를 밀어 거리를 끊는다.
- **쓸기(sapu)**: 발등·정강이로 상대 발목 옆을 낮게 쓸어 균형을 걷어낸다.

## 진입·트래핑 (inside-angle trapping)

- 상대 직선 공격이 시작될 때 사선으로 비켜 들어가 상대 리드팔의 안쪽(또는 바깥쪽) 각도를 잡는다.
- **kontrol**: 한 손으로 상대 손목·전완을 잡고 다른 손바닥·전완으로 상대 팔을 내 몸 옆에 눌러 고정한다.
- 고정한 팔을 타고 바로 `tampar` 또는 `sikut`를 넣거나, 고정한 상태로 상대 다리를 노려 `sapu`로 이어 간다.
- **손 교체 금지(no phantom hand swap)**: 한 번 잡은 손의 좌우가 컷 안에서 바뀌지 않는다. 팔은 상대 팔에 계속 닿아 있다.
- 두 팔이 겹쳐 보이지 않게 3/4 사선 측면을 쓰고, 프레임마다 두 손 두 발을 유지한다.

## 쓸기·테이크다운 (sapu)

- **sapu luar / sapu dalam**: 상대 발 바깥쪽 또는 안쪽을 발등·정강이로 낮게 쓸면서, 동시에 어깨·전완으로 상대 상체를 그 방향으로 민다.
- 상대 무게가 한 발에 쏠리거나 앞발을 내딛는 순간이 쓸기 타이밍이다.
- 쓸린 상대는 한쪽 무릎을 꿇거나 엉덩이·등으로 주저앉는다. 넘어뜨린 뒤에는 내 지지발로 바닥을 디디고 거리를 두며 일어난다.
- 넘어진 상대 위로 얹혀 바닥에서 얽히지 않는다(팔다리 복제·실루엣 병합 방지). AI 영상은 쓸기 직후 컷으로 끊어도 된다.

## 선택 무기 전이 라인 (단검·카람빗 한 자루)

- 기본은 빈손이다. 무기를 쓸 때만 `prop`·`attach`로 한 자루를 선언한다(무기 소환 금지 — 선언 없으면 칼이 손에 나타나지 않는다).
- 손 궤적은 빈손 `tampar`·`sikut`와 같다: 손바닥이 닿던 선을 짧은 칼끝이 지나가고, 팔꿈치가 팔꿈치로 닿던 곳을 칼날 앞면이 스친다.
- 두 자루를 동시에 쥐거나 `kali-dual`처럼 양손을 독립 궤적으로 흐르게 하지 않는다. 빈손 장면에는 칼 단어를 쓰지 않는다.

## 방어·응수

- 손바닥·전완으로 상대 팔을 옆으로 밀어 각도 밖으로 보낸다. 막은 손은 즉시 상대 팔을 잡아 고정으로 전환한다.
- 낮은 자세로 상대 직선 주먹을 사선으로 피한다(머리만 꺾지 않고 몸통 전체가 낮게 이동).
- 상대 쓸기에 대응: 앞무릎을 들어 발을 뺀 뒤, 쓴 발을 밟거나 사선으로 물러난다.
- 상대 트래핑에 대응: 잡힌 손목을 안쪽으로 회전해 빼고, 다른 손으로 상대 팔을 눌러 중심을 되찾는다.

## 운동 사슬·반동

- 손바닥·팔꿈치: `골반(pelvis) → 몸통(torso) → 어깨(shoulder) → 손바닥/팔꿈치`.
- 발차기·쓸기: `지지발 피벗 → 골반 회전 → 힙(hip) → 다리 → 접촉점`. 다리만 들어 올리면 낮은 중심이 무너진다.
- 쓸기는 발만 걷는 게 아니라 몸통 이동과 상체 밀기가 같은 박자다.
- 반동은 질량에 비례한다: 낮은 자세에서 무거운 상대를 쓸면 내 중심도 크게 기울므로 지지발을 넓게 잡는다.

## 풋워크

- 사선 `langkah` 스텝과 지지발 피벗으로 상대 측면을 잡는다. 큰 점프·뛰어들기 금지.
- 공격 후에는 뒷발로 물러나 각도를 다시 만든다. 낮은 자세는 유지하되 발이 꼬이지 않게 한다.
- 이동은 `movements`로 선언된 것만 한다.

## 타이밍

- 상대가 직선 주먹을 뻗기 시작하는 순간이 사선 진입 타이밍이다.
- 상대가 앞발에 무게를 싣는 순간이 `sapu`, 무게가 뒷발로 가는 순간이 앞차기·로우킥 타이밍이다.
- 트래핑 후 상대가 반대손을 올리기 전에 팔꿈치·손바닥이 들어간다.
- 쓸기 후에는 바로 일어나 거리를 만든다. 바닥에 머물지 않는다.

## Choreo DSL 예시

현재 파싱 가능한 선언 (근접 거리 0.9m, 카메라는 −z에서 +z를 본다):

```
physics preset=realistic
lens standard35
camera at(0, 2, -20)
actor S = biped(mass=70, scale=1.0)
actor O = biped(mass=74, scale=1.0)
S at(-0.45, 0, 0)
O at(0.45, 0, 0)
```

실행 가능한 어휘(엔진 지원, 위 선언과 함께 실행 검증됨):

```
S | stance(guard) | punch(target=head, arc=straight, dur=0.16, hand=left)
O | parry(contact=hand, delay=0.05) | punch(target=torso, arc=cross, dur=0.20, hand=right)
S | parry(contact=forearm, hand=left, delay=0.06) | punch(target=torso, arc=hook, dur=0.16, hand=right)
O | parry(contact=hand, delay=0.05)
S | elbow(target=head, step=0.40, dur=0.18, hand=right)
O | parry(contact=forearm, delay=0.05) | escape(dur=0.40)
```

손바닥·트래핑·쓸기·넘어뜨리기 선언(액션 블로킹 선언, `validate_blocking` passed):

```json
{
  "layout": "diagonal_3q",
  "cast": [
    {"id": "silat", "faction": "ally", "lane": "center", "at": [-0.55, 0.2], "facing": "outward",
     "silhouette": "black wrap trousers, dark batik shirt, barefoot", "colors": ["#2E4053"]},
    {"id": "opponent", "faction": "enemy", "zone": "foreground_center",
     "silhouette": "gray hoodie, black pants", "colors": ["#7F8C8D"]}
  ],
  "actions": [
    {"actor": "silat", "verb": "punch", "target": "opponent", "range": "melee",
     "contact": {"part": "open palm -> jaw", "distance_m": 0.75},
     "causation": {"contact_part": "open palm -> jaw", "force_dir": "across and slightly up",
                   "collapse": "head turns away, guard opens"}},
    {"actor": "silat", "verb": "grapple", "target": "opponent", "range": "melee",
     "contact": {"part": "lead hand -> opponent wrist", "distance_m": 0.6}},
    {"actor": "silat", "verb": "elbow", "target": "opponent", "range": "melee",
     "contact": {"part": "elbow -> temple", "distance_m": 0.55},
     "causation": {"contact_part": "elbow -> temple", "force_dir": "forward and up",
                   "collapse": "head snaps sideways, knees buckle"}},
    {"actor": "silat", "verb": "kick", "target": "opponent", "range": "melee",
     "contact": {"part": "instep -> opponent ankle", "distance_m": 0.9},
     "causation": {"contact_part": "instep -> opponent ankle", "force_dir": "sideways across the mat",
                   "collapse": "ankle swept out, drops to one knee"}},
    {"actor": "silat", "verb": "throw", "target": "opponent", "range": "melee",
     "contact": {"part": "shoulder and reaping leg -> chest and calf", "distance_m": 0.65},
     "causation": {"contact_part": "shoulder and reaping leg -> chest and calf",
                   "force_dir": "backward and down",
                   "collapse": "falls onto the back, lands clear of the reaping leg"}}
  ]
}
```

## lint 주의점

- 결투 DSL: `kick`·`throw`는 `unsupported`로 반환된다 — 쓸기·넘어뜨리기는 `action_blocking`의 `kick`·`throw`로 선언한다.
- `blocking_melee_range`: 근접 action은 `contact: {part, distance_m}`가 0.5~1.0m 대역이어야 한다.
- `blocking_physics_causation`: `punch`·`elbow`·`kick`·`throw`는 넘어짐·밀림 동사라 `[접촉 부위 → 힘 방향 → 붕괴 자세]` 3박자가 필요하다.
- `blocking_offhand_unpinned`: `grapple`은 대상 이름과 0.5~1.0m 접촉 거리가 있어야 통과한다(허공 잡기 금지).
- `blocking_move_unannounced`: 각도 이동·교차는 `movements`(종류·경로·시각) 선언이 있어야 통과한다.
- 선택 무기 라인은 `prop`·`attach` 선언이 있을 때만 유효하다. 선언 없는 장면에서 칼이 나타나면 소품 무결성 위반이다.
- 손 교체·팔 겹침·낮은 중심·쓸기 후 안전 착지는 자동 lint가 아니라 프레임 눈 검수 항목이다.

## 상대 유파 대응

- 영춘권 상대: 좁은 중심선 연쇄직권이다. 사선으로 비켜 리드팔을 고정하고 손바닥·팔꿈치로 각도 안쪽을 친다.
- 복싱 상대: 상단 가드가 높고 잽이 빠르다. 낮은 자세로 잽을 비킨 뒤 앞발을 노려 쓸거나 몸통으로 파고든다.
- 태권도 상대: 긴 다리 발차기다. 발차기 체임버 전에 사선으로 들어가 쓸기, 차기가 끝나면 팔꿈치.
- 칼리 쌍무기 상대: 양손에 무기가 있다. 한 손(먼 팔)을 고정하고 다른 손으로 팔꿈치를 넣거나 다리를 쓸어 거리를 만든다. 내 쪽 무기는 선언이 있을 때만 한 자루.
- 주짓수 상대: 다리를 잡으러 온다. 쓸기로 먼저 균형을 걷고, 잡히기 전에 사선 스텝으로 빠진다.
