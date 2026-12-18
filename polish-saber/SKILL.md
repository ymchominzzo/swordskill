# polish-saber — 폴란드 사브르 스킬

동유럽 사브르 검술 전통. 손목 회전으로 칼날 궤적을 둥글게 만드는 베기가 특징이다.

자료 주의: 지역·시대별 편차가 크다. 아래는 공개된 공통 원리의 추상화다.
실전 효능을 보장하지 않는다. 연출·시뮬레이션용 동작 어휘다.

## 자세

- 칼을 몸 옆에 들고 손목 회전 준비.
- 칼끝을 상대 쪽으로 겨누는 기본 자세.

## 공격 궤적

- 손목 회전 베기: 칼날이 원을 그리며 들어온다.
- 사선·수평 베기 연속.
- 찌르기는 보조.

## 블록·응수

- 칼날로 받아 흘리고 회전 베기로 응수한다.
- 거리 밖으로 물러나 궤적을 비운다.

## 풋워크

- 전후 스텝과 각도 전환이 빠르다.

## 타이밍

- 회전 궤적의 방향이 바뀌는 순간이 빈틈이다.
- 연속 베기 박자를 끊어 친다.

## Choreo DSL 예시

현재 파싱 가능한 선언:

```
physics preset=realistic
actor A = biped(mass=70, scale=1.0)
actor B = biped(mass=70, scale=1.0)
prop bladeA = rigid(mass=0.9)
prop bladeB = rigid(mass=0.9)
attach(bladeA, A.hand_r)
attach(bladeB, B.hand_r)
A at(-0.85, 0)
B at(0.85, 0)
```

실행 가능한 검격 어휘(엔진 지원, 위 선언과 함께 실행 검증됨):

```
A | guard(ready) | strike(target=head, arc=diagonal, blade=0.85, dur=0.30, step=0.2)
B | parry(contact=mid_blade, delay=0.08) | strike(target=torso, arc=horizontal, blade=0.85, dur=0.30)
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
- 회전 궤적은 arc=diagonal/horizontal로만 선언된다. 원 궤적 자체는 엔진이 보지 않는다.

## 상대 유파 대응

- 킬리치 상대: 같은 곡도 계열이라 궤적 대결이 된다.
- 레이피어 상대: 찌르기 직선에 회전 베기로 칼을 쳐낸다.
