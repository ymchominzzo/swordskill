# judo — 유도 스킬 (그립·쿠즈시·메치기·낙법)

도복 그립 싸움(`kumi-kata`)으로 상대 균형을 무너뜨리고(`kuzushi`), 내 몸을 상대 아래·측면에 넣어(`tsukuri`),
던지는(`kake`) 메치기 무술. 업어치기(`seoi-nage`), 바깥다리걸기(`osoto-gari`), 허벅다리걸기(`uchi-mata`)가 대표 기술이며,
던져지는 쪽의 안전한 낙법(`ukemi`)까지가 한 동작 세트다. 바닥에서 얽히는 주짓수와 달리,
스탠딩 그립·메치기·낙법 피니시가 중심이고 던진 뒤 바닥 얽힘으로 이어 가지 않는다.

자료 주의: 공개된 유도 기본 원리의 추상화다. 실전 효능을 보장하지 않는다.
연출·시뮬레이션용 동작 어휘다. 판정 수치는 Choreo 엔진의 2D 근사와 가정 상수 기반이다.
던지기 구간은 choreo `action_blocking` 선언(`validate_blocking`)으로 검증한다.
`motion-chain/SKILL.md` 공통 잠금을 함께 확인한다.

## 상대 유파와의 구분

- **주짓수(bjj) 대비**: 주짓수는 클린치→태클→바닥 2-앵커 가드·탑 싸움이 중심이다. 유도는 스탠딩 그립에서
  상대 균형을 깨고 던져 낙법으로 끝낸다. 던진 뒤 상대 위로 얹혀 바닥에서 얽히지 않는다(팔다리 복제·실루엣 병합 방지).
- **레트웨이·클린치 타격 대비**: 레트웨이는 목덜미·무릎·팔꿈치 타격이다. 유도는 깃·소매 그립과
  당김–회전–지지발 박차기로 상대를 공중에 띄워 던진다.

## 자세·그립 (kumi-kata)

- **자연체(shizentai)**: 발을 어깨너비로 벌리고 상체를 곧게 세워 체중을 양발에 고르게 둔다.
- **방어체(jigotai)**: 무릎을 굽히고 골반을 낮춰 상대 그립과 메치기를 버틴다.
- **기본 그립**: 한 손은 상대 깃(lapel)을, 다른 손은 소매(sleeve)를 잡는다. 잡은 팔을 몸에서 떼어 길게 유지해 상대가 몸을 못 붙이게 한다.
- 그립 싸움: 상대가 잡으려는 손을 손목 회전·팔꿈치로 쳐내고, 내가 먼저 안쪽 깃·소매를 잡는다.
  그립이 없으면 메치기도 없다.
- 상대가 깃을 잡고 팔을 펴면 내 어깨를 돌려 그립을 끊고 다시 잡는다. 상대 손을 주머니처럼 내 몸에 붙이지 않는다.

## 쿠즈시 → 츠쿠리 → 카케 (3박자)

- **쿠즈시(kuzushi)**: 상대 무게중심을 앞·뒤·옆(대각선 포함)으로 기울게 만든다. 소매를 위로, 깃을 아래로 당기면 상대 발끝으로 무게가 실린다.
- **츠쿠리(tsukuri)**: 내 몸을 상대 아래·측면에 넣는다. 등이 상대 가슴에 닿게, 골반을 상대 골반보다 낮게, 발은 상대 발 안쪽/바깥에 둔다.
- **카케(kake)**: 지지발로 바닥을 박차고 골반을 회전·확장하며 상대를 던진다.
- 세 박자는 한 리듬이다. 츠쿠리에서 멈추면 상대가 반대로 되밀거나 내 다리를 잡는다.

## 메치기 (hip / foot / shoulder throws)

- **seoi-nage(업어치기, shoulder throw)**: 상대 소매를 내 어깨 위로 당겨 넣고, 등(어깨·힙)을 상대 가슴·골반에 맞대고 골반을 낮춘다.
  앞으로 당기며 팔을 펴고 허리를 펴서 상대를 어깨 너머로 던진다. 상대가 앞으로 무게를 실을 때 들어간다.
- **osoto-gari(바깥다리걸기, foot throw)**: 상대 오른쪽 다리 바깥에서 내 오른 다리로 상대 다리 뒤를 걸고,
  상체(깃·소매)로 상대 머리·가슴을 뒤로 밀어 넘어뜨린다. 깃을 위로, 소매를 아래로 당기며 몸을 붙인다.
- **uchi-mata(허벅다리걸기, inner-thigh throw)**: 지지발 앞꿈치를 피벗하고 상대 다리 사이에 내 안쪽 허벅지를 끼운다.
  상대 무게를 한 발에 쏠리게 한 뒤 다리로 쓸어올리며 몸을 돌려 던진다.
- **o-goshi(엉덩이치기)**: 상대 팔을 내 등에 감고 골반을 상대 골반에 붙여 앞으로 당기며 엉덩이로 던진다.
- 거리: 그립·메치기 접촉은 0.5~0.75m 포켓이다. 멀리서 팔만 뻗어 당기면 츠쿠리가 없다.

## 낙법 피니시 (ukemi)

- 던져지는 쪽은 **낙법(ukemi)**으로 착지한다: 턱을 당기고 등(또는 옆구리)을 둥글게 말아 충격을 분산하고,
  한쪽 팔 전체로 바닥을 내려친다(arm slap). 머리가 바닥에 부딪히지 않는다.
- 뒤 낙법(ushiro ukemi): 뒤로 넘어질 때 턱 당기고 한쪽 다리를 굽혀 엉덩이→등 순서로 구른다.
- 옆 낙법(yoko ukemi): 몸을 옆으로 돌려 옆구리와 팔 전체로 바닥을 친다.
- 던진 쪽은 상대 착지 방향을 확인하고 한 손을 뻗어(안전 유지) 스탠딩 자세로 돌아온다. 던진 뒤 위로 올라타지 않는다.
- 메치기 → 상대 발이 매트에서 뜨는 프레임 → 낙법 착지 프레임 → 스탠딩 복귀 순서를 키프레임으로 적는다.

## 방어·응수

- 그립 끊기: 상대 손목을 팔꿈치 방향으로 털어 내고 사선 스텝으로 각도를 바꾼다.
- 츠쿠리 방어: 상대가 등 돌리며 파고들면 골반을 뒤로 빼고(스프롤 성향) 무릎을 굽혀 상대가 내 뒤·아래로 못 들어오게 한다.
- 바깥다리걸기 방어: 상대가 내 바깥다리를 걸면 그 발을 빼고 상대를 반대로 미는 즉시 반격(같은 다리 걸기)로 이어 간다.
- 상대가 그립을 놓고 팔만 뻗으면 깃을 잡아 당겨 다시 그립 싸움으로 끌어들인다.

## 운동 사슬·반동

- 던지기: `지지발 박차기 → 골반 회전·확장 → 상체 당김 → 상대 무게중심 이동 → 던짐`.
  양손 그립의 당김 방향이 kake까지 유지돼야 한다.
- 업어치기: `골반 낮춤 → 등 맞대기 → 팔 당김 → 허리 펴기`. 허리를 먼저 펴기 전에 상대 가슴이 내 등에 닿아 있어야 한다.
- 반동은 질량에 비례한다: 상대가 무거우면 더 낮게 앉아 더 천천히 던지고, 내 몸도 더 크게 뒤로 쏠린다.
- 프레임마다 각 사람이 정확히 2팔 2다리이며 던지기·낙법 중 추가 팔다리를 만들지 않는다.

## 풋워크

- 발끝으로 매트를 짧게 끌며 원을 그리듯 이동한다. 발을 교차하거나 큰 점프를 하지 않는다.
- 상대의 발이 앞으로 나오는 순간 내 앞발을 상대 발 사이/바깥에 끼워 넣는다.
- 이동은 선언된 것만(`movements`). 선언 없는 교차·등 뒤 이동 금지.

## 타이밍

- 상대가 앞발을 내딛거나 뒤꿈치로 무게가 쏠리는 순간이 쿠즈시 타이밍이다.
- 상대 그립을 끊고 다시 잡히기 전, 상대가 레벨 체인지하는 순간이 메치기 진입이다.
- 츠쿠리와 카케는 끊지 않고 이어 간다. 던진 뒤 상대 낙법이 끝나는 것을 확인하고 스탠딩으로 복귀한다.

## Choreo DSL 예시

현재 파싱 가능한 선언 (근접 거리 0.84m, 카메라는 −z에서 +z를 본다):

```
physics preset=realistic
lens standard35
camera at(0, 2, -20)
actor J = biped(mass=81, scale=1.0)
actor O = biped(mass=78, scale=1.0)
J at(-0.42, 0, 0)
O at(0.42, 0, 0)
```

실행 가능한 어휘(엔진 지원, 위 선언과 함께 실행 검증됨 — 결투 DSL에는 `throw` verb가 없어 그립·클린치 진입까지를 보인다):

```
O | stance(guard) | punch(target=head, step=0.70, dur=0.20)
J | parry(contact=forearm, delay=0.08) | clinch()
J | grapple(target=lapel, step=0.80, dur=0.30)
O | parry(contact=hand, delay=0.06) | escape(dur=0.40)
```

그립·메치기·낙법 선언(액션 블로킹 선언, `validate_blocking` passed):

```json
{
  "layout": "diagonal_3q",
  "cast": [
    {"id": "judo", "faction": "ally", "lane": "center", "at": [-0.45, 0.2], "facing": "outward",
     "silhouette": "white judogi, black belt", "colors": ["#F2F2F2"]},
    {"id": "opponent", "faction": "enemy", "zone": "foreground_center",
     "silhouette": "navy judogi, white belt", "colors": ["#1F3A5F"]}
  ],
  "actions": [
    {"actor": "judo", "verb": "grapple", "target": "opponent", "range": "melee",
     "contact": {"part": "right hand -> lapel, left hand -> sleeve", "distance_m": 0.75}},
    {"actor": "judo", "verb": "throw", "target": "opponent", "range": "melee",
     "contact": {"part": "back and hip -> opponent chest", "distance_m": 0.6},
     "causation": {"contact_part": "back and hip -> opponent chest",
                   "force_dir": "upward, over the shoulder, and down",
                   "collapse": "feet leave the mat, lands on the back in a side breakfall"}},
    {"actor": "judo", "verb": "throw", "target": "opponent", "range": "melee",
     "contact": {"part": "reaping leg -> opponent calf", "distance_m": 0.7},
     "causation": {"contact_part": "reaping leg -> opponent calf",
                   "force_dir": "downward and backward",
                   "collapse": "falls backward, slaps the mat in a back breakfall"}},
    {"actor": "judo", "verb": "throw", "target": "opponent", "range": "melee",
     "contact": {"part": "inner thigh -> opponent inner thigh", "distance_m": 0.65},
     "causation": {"contact_part": "inner thigh -> opponent inner thigh",
                   "force_dir": "upward and across",
                   "collapse": "legs swept up and over, lands flat on the back"}}
  ]
}
```

## lint 주의점

- 결투 DSL: `throw`는 `unsupported`로 반환된다 — 메치기는 `action_blocking`의 `throw`로 선언한다.
- `blocking_melee_range`: 근접 action은 `contact: {part, distance_m}`가 0.5~1.0m 대역이어야 한다.
- `blocking_physics_causation`: `throw`는 넘어뜨리는 동사라 `[접촉 부위 → 힘 방향 → 붕괴 자세]` 3박자가 필요하다.
  붕괴 자세에는 낙법 착지(breakfall)를 적는다.
- `blocking_offhand_unpinned`: `grapple`은 대상 이름과 0.5~1.0m 접촉 거리가 있어야 통과한다.
- `blocking_faction_contrast`: 두 도복(흰 vs 네이비)·벨트 색이 겹치면 오류다.
- `blocking_figure_lock`: 두 사람의 위치·`facing`을 고정한다. 던지기 중 위치 이동은 `movements` 선언이 있어야 한다.
- 그립 연속성·쿠즈시–츠쿠리–카케 순서·낙법 착지·2팔 2다리·바닥 얽힘 금지는 자동 lint가 아니라 프레임 눈 검수 항목이다.

## 상대 유파 대응

- 주짓수 상대: 스탠딩 그립에서 다리 태클로 들어온다. 상대가 레벨 체인지하는 순간 내려앉지 말고 그립을 위로 당겨 메치기로 먼저 던지거나 스프롤.
- 복싱 상대: 주먹이 빠르다. 가드 뒤에서 상대 주먹을 지나쳐 소매·깃을 잡고 바로 쿠즈시.
- 레트웨이 상대: 클린치에서 팔꿈치·헤드버트가 온다. 목덜미를 내주지 말고 깃을 잡아 팔을 길게 유지하다가 클린치 밖에서 메치기.
- 펜칵 실라트 상대: 낮은 쓸기·각도 스텝이 온다. 발을 가볍게 들고 그립을 잡은 채 상대 각도를 따라가 메치기로 끌어당긴다.
- 일반격투 상대: 무릎·팔꿈치가 있다. 클린치 접촉 전에 깃·소매 그립으로 거리를 만들고, 들어오면 쿠즈시로 넘긴다.
