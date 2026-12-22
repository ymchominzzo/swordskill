# jeet-kune-do — 절권도 스킬 (끊는 공격·한 번의 폭발)

이소룡의 절권도 원리: 강한 쪽이 앞(리드)에 오는 스탠스, 상대 공격을 끊어내는 스톱킥·손끝 찌르기(눈),
리듬을 깨는 한 번의 폭발적 진입과 즉시 이탈, 낭비 없는 준비 동작(제로 윈드업).

자료 주의: 공개된 절권도 원리의 추상화다. 실전 효능을 보장하지 않는다.
연출·시뮬레이션용 동작 어휘다. 판정 수치는 Choreo 엔진의 2D 근사와 가정 상수 기반이다.
발차기 구간은 choreo `action_blocking`의 `kick` 선언으로 검증한다. `motion-chain/SKILL.md` 공통 잠금을 함께 확인한다.

## 자세 (강한 쪽 리드)

- **리드 스탠스**: 강한 손·발이 앞에 온다(보통 오른손·오른발이 앞, 왼쪽을 뒤에). 일반 권투의 약한 손 리드와 반대다.
- 리드 손은 눈·턱 높이에서 상대 얼굴을 향하고, 뒷손은 턱·가슴을 가리며 대기한다.
- 무릎을 약간 굽혀 어느 방향으로든 한 번에 터질 수 있는 중립 자세. 상체는 살짝 비틀어 앞손을 앞으로 보낸다.
- 준비 동작(윈드업) 없음: 팔을 뒤로 빼거나 어깨를 돌려 예고하지 않는다.

## 공격 궤적 (끊는 수)

- 리드 잽·손끝 찌르기(finger-jab): 리드 손가락을 편 손끝으로 상대 눈을 찌른다. `punch(target=head, arc=jab, dur=0.14, hand=left)`
  (왼손이 리드일 때) 또는 리드 손으로 선언. 거리는 0.75m 안쪽.
- 리드 스트레이트·훅: 리드 손으로 곧게/원호로 친다. `punch(target=torso, arc=straight, dur=0.15)`
- 스톱킥(oblique kick): 상대 앞무릎·정강이를 밟아 내리거나 차서 끊는다(대각선 아래 방향).
  엔진 결투 DSL에는 발차기 verb가 없으므로 `action_blocking` `kick` + `contact.distance_m`으로 선언한다.
- 로우 라인: 상대 다리(무릎·정강이)를 노리는 낮은 선.
- 연속 폭발(combinations): 한 번 진입해 2~3타를 같은 리듬으로 잇고, 마지막 타에 즉시 빠진다.

## 차단·응수 (intercepting)

- **끊는 타이밍**: 상대가 공격을 *시작하는 순간*을 맞받아 끊는다. 상대 궤적이 완성된 뒤 받아 내는 것은 절권도가 아니다.
- 손 흘리기(parry): 손바닥으로 상대 리드 손을 밀어 길을 열고 바로 리드 손으로 친다. `parry(contact=hand, delay=0.05)`
- 스톱킥으로 상대 전진 발을 먼저 차서 진입 자체를 끊는다.
- 끊은 뒤에는 같은 박자에 쳐야 한다(끊고 → 멈추지 않고 → 진입).

## 끊는 리듬 (broken rhythm)

- **한 번의 폭발적 진입 + 즉시 이탈**: 하나의 폭발적 진입(리드 스텝 45°) → 타격 → 출구 라인(사선 45°)으로 빠진다.
- 리듬을 깬다: 상대가 예측한 박자(1-2) 대신 빠름–빠름–느림 또는 빠름–정지–빠름으로 리듬을 바꾼다.
- 낭비 없는 동작(zero wasted wind-up): 준비·예비 동작을 넣지 않고, 회수 동작이 곧 다음 진입의 방향이 된다.
- 진입과 이탈은 한 세트다: 치고 서 있지 않는다.

## 풋워크

- 리드 발이 앞(강한 발). 짧은 폭발 스텝으로 진입하고, 출구는 사선 45°.
- 이동은 선언된 것만(`movements`). 선언 없는 교차·등 뒤 이동 금지.

## 타이밍

- 상대가 발을 내딛거나 주먹을 뻗기 시작하는 순간이 끊는 타이밍이다.
- 진입은 한 번에, 이탈은 즉시. 한 수가 끝나면 반드시 거리를 벌린다.

## Choreo DSL 예시

현재 파싱 가능한 선언 (근접 거리 0.9m):

```
physics preset=realistic
actor J = biped(mass=75, scale=1.0)
actor O = biped(mass=82, scale=1.0)
J at(-0.45, 0)
O at(0.45, 0)
```

실행 가능한 어휘(엔진 지원, 위 선언과 함께 실행 검증됨):

```
O | stance(guard) | strike(target=head, arc=diagonal, blade=0.9, dur=0.32)
J | parry(contact=mid_blade, delay=0.08) | punch(target=throat, arc=straight, dur=0.15)
O | parry(contact=hand, delay=0.05)
J | punch(target=head, arc=jab, dur=0.14, hand=left)
O | parry(contact=forearm, delay=0.05) | strike(target=torso, arc=diagonal, blade=0.9, dur=0.30)
J | parry(contact=mid_blade, delay=0.08) | escape(dur=0.40)
```

스톱킥(끊는 발차기) 선언(액션 블로킹 선언, `validate_blocking` passed):

```json
{
  "layout": "diagonal_3q",
  "cast": [
    {"id": "jkd", "faction": "ally", "lane": "left", "at": [-1.2, 0.1], "facing": "outward",
     "silhouette": "black track jacket, gray pants", "colors": ["#2E3A3F"]},
    {"id": "attacker", "faction": "enemy", "zone": "midground_center",
     "silhouette": "dark red hoodie, charcoal pants", "colors": ["#7A2E2E"]}
  ],
  "actions": [
    {"actor": "jkd", "verb": "kick", "target": "attacker", "range": "melee",
     "contact": {"part": "shin -> lead knee", "distance_m": 0.9},
     "causation": {"contact_part": "shin -> lead knee", "force_dir": "downward and back",
                   "collapse": "lead knee buckles, weight drops back"}},
    {"actor": "jkd", "verb": "punch", "target": "attacker", "range": "melee",
     "contact": {"part": "lead hand -> eyes", "distance_m": 0.7},
     "causation": {"contact_part": "lead hand -> eyes", "force_dir": "backward",
                   "collapse": "head snaps back"}}
  ]
}
```

## lint 주의점

- 결투 DSL: `kick`은 `unsupported`로 반환된다 — 스톱킥은 `action_blocking`의 `kick`으로 선언한다.
- `blocking_melee_range`: 근접 action은 `contact: {part, distance_m}` 0.5~1.0m 대역이어야 한다.
- `blocking_physics_causation`: `kick`·`punch`는 넘어짐·밀림 동사라 `[접촉 부위 → 힘 방향 → 붕괴 자세]` 3박자가 필요하다.
- `blocking_friendly_fire`·`blocking_faction_contrast`: 표적은 적만, 아군 실루엣·색은 적과 대비된다.
- 리치: `punch`는 0.75m 고정(가정)이다. 근접 진입(`step=`) 없이 검 간격에서 쓰면 miss다.
- 같은 손 연타는 회복 간격(STRIKE_RECOVERY 0.15s)에 걸린다. 리드 손·뒷손을 번갈아 선언한다.
- 리드 스탠스(강한 쪽 앞), 제로 윈드업, 진입→이탈 한 세트는 자동 lint가 아니라 프레임 눈 검수 항목이다.

## 상대 유파 대응

- 복싱 상대: 가드가 좁고 연타가 빠르다. 리드 스톱킥으로 진입을 끊고 손끝 찌르기로 가드를 연다.
- 영춘권 상대: 좁은 중심선 연쇄직권이다. 리드 스톱킥으로 거리를 끊고 사선 출구로 빠진다.
- 태권도 상대: 긴 발차기다. 리드 발로 상대 앞무릎을 먼저 친다(스톱킥).
- 일반격투 상대: 클린치가 위협이다. 한 번 진입해 치고 즉시 사선으로 빠진다.
