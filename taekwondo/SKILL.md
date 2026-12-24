# taekwondo — 태권도 스킬 (긴 사거리 발차기)

발차기 중심의 긴 사거리 맨몸 유파. 지지발 피벗 회전으로 골반을 돌려(hip turnover)
차기 준비(체임버, chamber) → 차기(extend) → 재체임버(rechamber)로 이어 붙인다.

자료 주의: 공개된 태권도 기본 원리의 추상화다. 실전 효능을 보장하지 않는다.
연출·시뮬레이션용 동작 어휘다. 판정 수치는 Choreo 엔진의 2D 근사와 가정 상수 기반이다.
결투 DSL에는 발차기 verb가 없다. 발차기 구간은 choreo `action_blocking`의 `kick` 선언으로 검증한다.
`motion-chain/SKILL.md` 공통 잠금을 함께 확인한다.

## 자세

- 경기 자세(품새·겨루기 공통): 양발을 어깨너비보다 좁게, 무릎을 살짝 굽히고 앞발·뒷발로 체중을 나눠 싣는다. 상체는 비스듬히(45°).
- 두 손은 허리춤에서 턱 높이 사이에 두고 턱을 가린다.
- 차기 준비(체임버): 무릎을 골반 높이로 들어 올린다(무릎 들기). 이때부터 나가는 발이 가려진다.
- 지지발 피벗: 차는 발의 방향에 맞춰 지지발 앞꿈치를 회전(90~180°). 지지발을 고정한 채 다리만 돌리면 무릎이 꺾인다.

## 발차기 궤적

- 앞차기(front kick): 체임버에서 무릎을 펴 앞으로 밀어낸다. 발바닥·앞꿈치로 찬다. 낮게(무릎·배)도 쓴다.
- 돌려차기(roundhouse): 지지발 피벗 + 골반 회전(힙 턴오버)으로 발등·정강이를 수평 원호에 싣는다. 중단(배·갈비)·상단(머리).
- 옆차기(side kick): 체임버에서 정강이·발꿈치로 직선으로 밀어낸다. 상체는 반대로 기울여 균형을 잡는다.
- 뒤차기·뒤돌려차기: 상체를 먼저 회전해 등을 보이고, 시선(head turn)이 표적을 먼저 잡은 뒤 뒷꿈치로 찬다.
- 내려찍기·후려차기: 높은 궤적을 위에서 아래로. 머리 높이에서 속도를 줘 낮춘다.
- 주먹 보조: 정권지르기(punch)는 체임버 없이 바로 나간다. `punch(target=chin, step=0.8, dur=0.18)`.

## 힙 턴오버·체임버–익스텐드–리체임버 사이클

- 모든 차기는 세 박자다: ① **체임버**(무릎 들기) → ② **익스텐드**(무릎 펴며 접촉) → ③ **리체임버**(무릎 당기기) → 지면 착지.
- 체임버 없이 다리를 펴서 휘두르면(whip) 컨트롤 없는 궤적이 된다.
- **힙 턴오버**: 골반을 먼저 돌리고 다리가 그 회전을 이어받는다(`골반 → 힙 → 다리 → 접촉점`).
- 반동: 차기 반동과 균형을 위해 상체가 차기 반대 방향으로 기울고, 지지발 끝이 회전한다.

## 공중 기술 경고 (airborne balance)

- 뛰어차기·회전차기·두 발로 차는 기술은 지지발이 지면을 떠난다.
- 경고 규칙: 높이와 회전 수를 경고 기준으로 표시하고(스타일 과장 시 다이얼로 해제 가능), 착지 키프레임(무릎 굽혀 착지)을 반드시 적는다.
  착지가 없으면 공중에 떠 있는 프레임이 이어진다.
- 공중 기술은 상대와의 간격이 확보될 때만 쓴다(발이 닿는 거리에서 회전을 시작하면 몸이 겹친다).
- 무게 중심·속도·회전 각도를 같은 박자로 적는다(몸이 먼저 뜨고 발만 나중에 도는 궤적 금지).

## 방어·응수

- 다리 막기: 무릎을 올려 정강이로 상대 발차기를 받는다.
- 옆발 스텝(빼기): 상대 차기 궤적 밖으로 사선 스텝. 궤적이 완성되기 전에 빠진다.
- 손은 턱을 가린 채 내리지 않는다(주먹 보조 타격 대비).
- 받아서 바로 반격: 상대 차기가 끝나고 착지하는 순간이 내 차기 타이밍이다.

## 풋워크

- 앞발·뒷발 스텝으로 거리 조절. 차기 시 지지발 피벗이 먼저다.
- 이동은 선언된 것만(`movements`). 선언 없는 교차·회전·순간이동 금지.

## 타이밍

- 상대가 체임버를 드는 순간이 먼저 차기 타이밍이다(상대 발이 내 몸에 닿기 전).
- 차기 후 리체임버로 무릎을 당겨 상대 반격(받아차기)을 끊는다.
- 긴 사거리(다리 + 골반 회전 ≈ 1m 안쪽)를 유지하고, 팔 닿는 거리(0.8m 이내)에서 발차기는 예고가 길다.

## Choreo DSL 예시

Choreo 결투 DSL(`engine.py`)은 발차기 verb를 파싱하지 않는다(`unsupported`). 발차기 동작은
`action_blocking` 선언의 `kick`(근접 접촉 거리 0.5~1.0m)으로 검증한다(verdict/1, `passed: true`, error·warning 0):

```json
{
  "layout": "diagonal_3q",
  "cast": [
    {"id": "kicker", "faction": "ally", "lane": "center", "facing": "outward",
     "silhouette": "white dobok with black trim", "colors": ["#F2F2F2"]},
    {"id": "attacker", "faction": "enemy", "zone": "foreground_center",
     "silhouette": "charcoal hoodie and black pants", "colors": ["#22252B"]}
  ],
  "actions": [
    {"actor": "kicker", "verb": "kick", "target": "attacker", "range": "melee",
     "contact": {"part": "instep -> jaw", "distance_m": 0.9},
     "causation": {"contact_part": "instep -> jaw", "force_dir": "backward and to the side",
                   "collapse": "head snaps back, stumbles off balance"}}
  ]
}
```

결투 DSL에서 주먹 보조만 쓸 때(위 선언과 함께 실행 검증됨):

```
physics preset=cinematic
actor K = biped(mass=68, scale=1.0)
actor O = biped(mass=72, scale=1.0)
K at(-0.75, 0)
O at(0.75, 0)
```

```
O | stance(guard) | punch(target=head, step=0.6, dur=0.20)
K | parry(contact=forearm, delay=0.08) | punch(target=chin, step=0.6, dur=0.18)
O | parry(contact=hand, delay=0.07)
```

## lint 주의점

- `blocking_melee_range`: 발차기는 `contact: {part, distance_m}`가 필수이고 `distance_m`이 0.5~1.0m 밖이면 오류다.
- `blocking_physics_causation`: `kick`은 넘어짐·밀림 동사라 `[접촉 부위 → 힘 방향 → 붕괴 자세]` 3박자가 필요하다.
- `blocking_move_unannounced`: 스텝·회전 이동은 `movements`(종류·경로·시각) 선언이 있어야 통과한다.
- `blocking_faction_contrast`: 아군·적군 실루엣·색이 겹치면 오류다.
- 결투 DSL: `kick`은 `unsupported`로 반환된다 — 결투 엔진에는 `punch`/`elbow`/`knee`만 있다.
- 체임버–익스텐드–리체임버 순서, 공중 기술의 착지 프레임, 지지발 피벗은 자동 lint가 아니라 프레임 눈 검수 항목이다.

## 상대 유파 대응

- 복싱 상대: 근거리 주먹이 빠르다. 발차기 사거리(긴 리치)에서 체임버를 보여 주고 앞차기로 간격을 끊는다.
- 우슈 상대: 낮은 자세와 원형 궤적. 낮게 앉으면 상단 돌려차기로 내려찍고 사선 스텝으로 빠진다.
- 일반격투 상대: 클린치로 들어온다. 차기 후 리체임버로 무릎을 당겨 클린치를 끊는다.
- 절권도 상대: 스톱킥이 내 체임버를 먼저 친다. 리듬을 바꿔 두 번째 체임버에서 회전차기로 답한다.
