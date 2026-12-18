# krabi-krabong — 크라비 크라봉 (태국) 스킬

태국 전통 무기술. 검(크라비)과 봉(크라봉) 등을 다루며, 춤 같은 자세 전환과 리듬이 특징이다. 쌍검 운용은 이 스킬 범위 밖으로 둔다.

자료 주의: 유파별 편차가 크다. 아래는 공개된 공통 원리의 추상화다.
실전 효능을 보장하지 않는다. 연출·시뮬레이션용 동작 어휘다.

## 자세

- 리듬 있는 기본 자세: 체중을 번갈아 실으며 칼을 든다.
- 자세 전환에 춤 동작이 섞인다.

## 공격 궤적

- 베기·찌르기 기본기.
- 회전 베기와 낮은 자세에서의 올려베기.

## 블록·응수

- 칼날로 받아 흘리고 자세 전환으로 응수한다.
- 몸을 낮춰 궤적을 비운다.

## 풋워크

- 리듬 스텝: 일정한 박자로 전후·좌우 이동.
- 회전 이동으로 각도를 바꾼다.

## 타이밍

- 박자가 일정해 읽기 쉽다. 박자를 깨는 수가 응수 타이밍.
- 자세 전환 구간이 빈틈이다.

## Choreo DSL 예시

현재 파싱 가능한 선언:

```
physics preset=realistic
actor A = biped(mass=70, scale=1.0)
actor B = biped(mass=70, scale=1.0)
prop bladeA = rigid(mass=0.8)
prop bladeB = rigid(mass=0.8)
attach(bladeA, A.hand_r)
attach(bladeB, B.hand_r)
A at(-0.775, 0)
B at(0.775, 0)
```

실행 가능한 검격 어휘(엔진 지원, 위 선언과 함께 실행 검증됨):

```
A | stance(ready) | strike(target=torso, arc=diagonal, blade=0.7, dur=0.32, step=0.3)
B | parry(contact=mid_blade, delay=0.09) | strike(target=wrist, arc=horizontal, blade=0.7, dur=0.30, step=0.2)
A | parry(contact=forte, delay=0.08)
```

## lint 주의점

- 관통: 칼날이 몸통·머리 볼륨을 통과하는 프레임이 있으면 차단 오류.
  공격 궤적은 상대 칼날이나 목표 표면에서 멈춰야 한다.
- 접촉 지점: 블록은 칼날 중간 구간(param 0.3~0.7)에서 받는 것이 기본.
  칼끝(param 1.0 근처) 접촉은 지렛대가 불리해 lint 경고 대상이다.
- 인과 순서: 블록 접촉 시각이 공격 도달 시각보다 늦으면 이미 맞은 것이다.
  상대 궤적을 `inspect`로 확인하고 타이밍을 맞춘다.
- 배율·거리: 개체 scale과 간격이 선언과 다르면 궤적이 전부 어긋난다.
- 리듬은 dur 간격으로만 반영된다. 박자 자체는 lint 대상이 아니다.

## 상대 유파 대응

- 칼리 계열은 쌍무기라 보류 대상이다. 단검 단일 운용 상대와만 붙인다.
- 도술 상대: 회전 베기 대결이 된다.
