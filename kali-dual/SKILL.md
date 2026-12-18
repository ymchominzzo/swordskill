# kali-dual — 칼리 쌍무기 (필리핀) 스킬

필리핀 무술 칼리/아르니스의 쌍단검·쌍막대 운용. 양손이 번갈아
공격·방어를 나눠 맡고, 한 손이 막는 동안 다른 손이 친다.
2026-12-18 Choreo 엔진 다중 얽힘 판정(양손 궤적 동시 판정)이
들어가 보류가 해제되어 추가됐다.

자료 주의: 유파별 편차가 크다. 아래는 공개된 공통 원리의 추상화다.
실전 효능을 보장하지 않는다. 연출·시뮬레이션용 동작 어휘다.

## 자세

- 양손 모두 무기. 한 손은 앞(공격), 한 손은 뒤(방어·대기).
- 몸을 비스듬히 세워 양손 궤적이 겹치지 않게 한다.

## 공격 궤적

- 쌍동시 공격: `dual_strike` — 양손 궤적이 같은 시간축에 놓인다.
  상대가 한 칼뿐이면 하나는 막히고 하나는 들어간다.
- 교대 공격: 오른손 베기 직후 왼손 찌르기. 같은 손 연타는
  엔진이 자기 궤적 겹침(entanglement)으로 잡는다.

## 블록·응수

- 양손 동시 방어: 왼손·오른손 `parry(hand=left|right)`를 따로
  선언하면 동시 공격 2개를 각각 막을 수 있다.
- 한 손으로 연쇄 블록하면 접촉 간격이 회복 시간(0.18s 가정)보다
  짧을 때 chain block 실패로 판정된다. 쌍무기의 이점이 여기 있다.

## 풋워크

- 삼각 스텝으로 각도를 바꾸며 양손 궤적을 교차시킨다.
- 표적 전환: `switch_target(from=, to=)`으로 3인전에서 대상을 바꾼다.

## 타이밍

- 동시 공격의 핵심은 상대 방어 손 수보다 공격 궤적이 많은 것.
- 교대 공격 간격이 상대 블록 회복보다 짧으면 두 번째가 들어간다.

## Choreo DSL 예시

실행 검증됨 (test_multi.py dual 케이스와 같은 구조):

```
physics preset=realistic
actor A = biped(mass=70, scale=1.0)
actor B = biped(mass=80, scale=1.0)
prop bladeL = rigid(mass=0.4)
prop bladeR = rigid(mass=0.4)
attach(bladeL, A.hand_l)
attach(bladeR, A.hand_r)
A at(-0.9, 0, 0)
B at(0.9, 0, 0)
at(0.0) A | dual_strike(target_actor=B, target=torso, blade=0.75, dur=0.30, step=0.3)
at(0.1) B | parry(contact=mid_blade, hand=right)
```

판정: 한쪽 parried(관통 0m), 다른 쪽 hit_unblocked(관통 0.200m).
상대가 양손으로 막으면 둘 다 parried.

## lint 주의점

- entanglement: 같은 손 궤적 겹침, 연쇄 블록 간격 부족.
- 궤적 교차는 결과 `entanglement.crossings`에 보고된다. 교차 자체는
  실패가 아니고, 막지 못한 동시 공격이 실패다.
- 접촉 지점·관통·타이밍 규칙은 단검과 동일하다.

## 상대 유파 대응

- 장검 상대: 동시 공격으로 방어 손 수를 초과시키는 것이 기본.
- 쌍무기 상대: 양손 방어 선언이 없으면 한쪽이 반드시 들어간다.
- 1대2 상황: 양손 방어로 연쇄 블록 간격 제한을 피한다.
