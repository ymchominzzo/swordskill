# bjj — 주짓수·그래플링 스킬 (저오클루전 AI 영상 제약형)

주짓수·그래플링을 AI 영상(Flow/Veo)으로 만들 때의 제약을 전제로 한 동작 어휘.
바닥에서 팔다리가 뒤엉키는 완전한 그라운드 얽힘은 분신술·팔다리 복제·몸통 병합을 부르므로 피하고,
서 있는 클린치 → 싱글렉·더블렉 태클 진입 → 명확한 상·하(탑/가드) 두 실루엣 분리로만 그린다.

연출·시뮬레이션용 동작 어휘다. 실전 효능을 보장하지 않는다.
판정 수치는 Choreo 엔진의 2D 근사와 가정 상수 기반이다. 블로킹은 `action_blocking` 선언(`validate_blocking`)으로 검증한다.
`motion-chain/SKILL.md` 공통 잠금을 함께 확인한다.

## AI 영상 제약 (low-occlusion) — 먼저 읽는다

- **금지: 바닥 완전 얽힘(ground entanglement)**. 두 몸통이 한 덩어리로 겹치는 바닥 기술(암바·트라이앵글·리어네이키드 초크 등)은
  Flow/Veo가 몸통 경계를 잃어 **팔 4개·다리 3개·몸통 병합·얼굴 뒤바뀜**을 만든다.
- **금지: 정면 몸통 밀착 클린치**(가슴과 가슴이 붙어 서로의 얼굴이 몸통에 묻히는 구도), 얼굴이 상대 몸통·겨드랑이에 파묻히는 프레임.
- **대체 규칙**:
  - 3/4 사선 측면에서 두 실루엣 사이에 배경 틈(몸통 반폭 이상)이 보이게 한다.
  - 상·하 두 앵커(아래 `2-앵커`)를 화면에서 분리해 둔다. 앵커가 겹치면 컷을 자른다.
  - 동작 전환(클린치 → 태클 → 상·하)은 중간 형태를 비틀어 잇지 말고 컷으로 끊는다.
  - 두 사람 옷 색을 대비시킨다(흰 도복 vs 네이비 러시가드 등) — 경계가 읽혀야 팔다리 수를 셀 수 있다.
- 팔다리는 각 사람이 **정확히 2팔 2다리**다. 프레임마다 팔·다리 수를 검수하고 추가 팔다리를 만들지 않는다.

## 2-앵커 실루엣 분리 규칙

- **탑(top) 앵커**: 위에 있는 사람의 골반 중심 + 어깨선(두 점). 몸통이 위에서 덮는 형태.
- **가드(guard) 앵커**: 아래에 있는 사람의 어깨·머리 바닥 쪽 + 손(또는 발)이 상대 골반·소매를 잡은 두 점.
- 두 앵커(탑 골반–가드 어깨) 사이 최소 간격(몸통 반폭 이상)을 유지한다. 두 사람의 실루엣이 한 덩어리로 읽히면 실패다.
- 탑은 한쪽 무릎을 상대 골반 옆(3/4 측면)에 두고, 가드는 발로 상대 골반을 밀어(GTFO) 몸통 사이 거리를 만든다.
- `action_blocking` 선언으로 진영(주연 ally / 상대 enemy)·`silhouette`·`colors` 대비를 명시한다
  (여기서 enemy는 주연의 상대 선수를 뜻한다).
- 3D 프리비즈: `choreo_previz_bundle(passes='openpose,id_mask,blade')` 기본 `mask_occluded=True`·
  `occlusion_margin_m=0.12`(m)가 앞 엔티티에 가린 키포인트를 `None`으로 지우고, `id_mask` 패스가
  두 앵커의 가림을 픽셀 단위로 분리한다.

## 자세 (스탠딩)

- 클린치(웨스턴 타이 / 더블 언더훅): 양손을 상대 목덜미·팔 안쪽에 걸고 이마를 상대 어깨에 댄다(정면 밀착 금지, 측면 각도).
- 스탠딩 그립: 상대 소매·골반을 잡고 골반을 낮춘다. 레벨 체인지(무릎 굽힘·골반 낮춤)를 먼저 만든다.
- 싱글렉(single-leg): 한 손으로 상대 한쪽 다리(오금)를 감고 어깨를 상대 골반 밑에 넣는다.
- 더블렉(double-leg): 양손으로 양쪽 오금을 감고 어깨로 골반을 민다.
- 스프롤(sprawl): 엉덩이를 뒤로 빼고 발로 바닥을 밀어 상대 레벨 체인지 위로 내려앉는다.

## 태클 전환 (클린치 → 상·하)

- 클린치 → **레벨 체인지**(무릎 굽힘·골반 낮춤) → 팔로 다리 감기 → 어깨로 골반 밀기(측면 3/4 각도) →
  측면으로 넘기며 상·하 분리 → 착지 후 두 앵커 분리 → 다음 동작은 컷.
- 태클 진입 중에는 상대와 손 하나·발 하나만 접촉한다(몸통 접촉은 피한다). 접촉 부위와 거리를 선언한다.
- 넘어뜨린 뒤(탑이 상대 골반 옆 3/4에 무릎을 대고 앉는 사이드 포지션)는 한 프레임 정지 후 컷으로 끊는다.

## 방어·응수

- 스프롤: 싱글렉·더블렉에 배를 아래로 대고 엉덩이를 뒤로 뺀다.
- 크로스페이스·스파이더 가드: 손·발로 상대 골반·소매를 밀어 거리를 만들어 상대가 상위로 올라오지 못하게 한다.
- 클린치 끊기: 상대 목덜미 손을 떼고 팔꿈치로 밀어내며 한 발 물러선다.
- 넘어지면 즉시 옆으로 돌아(측면 각도) 가드·탑 자세로 앵커를 다시 분리한다.

## 풋워크

- 슈팅 스텝(한 발 앞·한 발 뒤의 낮은 스텝)으로 진입한다.
- 큰 뛰기는 금지. 이동은 `movements`(종류·경로·시각)로 선언된 것만.

## 타이밍

- 상대 발이 앞으로 나오는 순간이 싱글렉 타이밍이다.
- 상대가 레벨 체인지를 시작하는 순간이 스프롤 타이밍이다.
- 태클 진입 후 전환은 한 박자 빠르게, 넘어뜨린 뒤 상·하 분리를 먼저 만든다.

## Choreo DSL 예시

현재 파싱 가능한 선언 (결투 DSL, 스탠딩 클린치·태클 진입 구간):

```
physics preset=realistic
actor G = biped(mass=75, scale=1.0)
actor O = biped(mass=80, scale=1.0)
G at(-0.9, 0)
O at(0.9, 0)
```

실행 가능한 어휘(엔진 지원, 위 선언과 함께 실행 검증됨):

```
O | stance(guard) | punch(target=head, step=0.9, dur=0.22)
G | parry(contact=forearm, delay=0.10) | clinch()
G | grapple(target=shoulder, step=1.5, dur=0.40)
O | parry(contact=forearm, delay=0.12) | escape(dur=0.50)
```

상·하 2-앵커 실루엣 분리 + 옷 색 대비 선언(액션 블로킹 선언, `validate_blocking` passed):

```json
{
  "layout": "diagonal_3q",
  "cast": [
    {"id": "gi_white", "faction": "ally", "lane": "center", "at": [-0.5, 0.2], "facing": "outward",
     "silhouette": "white gi jacket, blue belt", "colors": ["#E9E9E9"]},
    {"id": "gi_navy", "faction": "enemy", "zone": "foreground_center", "at": [0.4, 0.6],
     "silhouette": "navy rashguard, black shorts", "colors": ["#1F2A44"]}
  ],
  "actions": [
    {"actor": "gi_white", "verb": "grapple", "target": "gi_navy", "range": "melee",
     "contact": {"part": "double collar tie -> neck", "distance_m": 0.7}},
    {"actor": "gi_navy", "verb": "throw", "target": "gi_white", "range": "melee",
     "contact": {"part": "shoulder -> hip", "distance_m": 0.6},
     "causation": {"contact_part": "shoulder -> hip", "force_dir": "downward and across",
                   "collapse": "sits back to open guard, two anchors apart"}}
  ]
}
```

## lint 주의점

- `blocking_melee_range`: 잡기·태클은 `contact.distance_m`이 0.5~1.0m 대역이어야 한다.
- `blocking_faction_contrast`: 두 사람 실루엣·색이 같거나 겹치면 오류다 — 흰 도복 vs 네이비 러시가드처럼 대비한다.
- `blocking_figure_lock`: 두 사람 위치(`lane`/`at`/`zone`)와 `facing`을 고정한다.
- `blocking_physics_causation`: `throw`처럼 넘어뜨리는 동사는 `[접촉 부위 → 힘 방향 → 붕괴 자세]` 3박자가 필요하다.
- `blocking_move_unannounced`: 이동은 `movements` 선언이 있어야 통과한다.
- 바닥 얽힘·추가 팔다리·얼굴 가림·2-앵커 간격은 자동 lint가 아니라 프레임 눈 검수 항목이다(가장 중요한 검수다).

## 상대 유파 대응

- 복싱 상대: 주먹이 빠르다. 잽 거리 안으로 들어가기 전에 클린치·레벨 체인지로 붙는다.
- 태권도 상대: 발차기 사거리가 길다. 차기를 잡아(발목 캐치) 싱글렉으로 이어 간다 — 잡은 발 외의 접촉은 피한다.
- 일반격투 상대: 무릎·팔꿈치가 있다. 클린치에서 이마를 어깨에 대고 상대 무릎을 끊는다.
- 우슈 상대: 낮은 자세·쓸기. 레벨 체인지 경쟁에서 먼저 골반을 낮춰 싱글렉을 건다.
