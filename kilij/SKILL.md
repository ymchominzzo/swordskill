# kilij — 킬리치 (터키 곡도) 스킬

오스만 곡도 검술. 짧고 넓은 칼날 끝부분의 무게로 베기 위력이 실리는 구조다.

자료 주의: 시대·용도별 편차가 크다. 아래는 공개된 공통 원리의 추상화다.
실전 효능을 보장하지 않는다. 연출·시뮬레이션용 동작 어휘다.

## 자세

- 칼을 어깨 옆에 들고 베기 준비.
- 칼끝을 아래로 내린 유인 자세.

## 공격 궤적

- 내려베기·사선 베기 중심.
- 칼날 끝 구간으로 베는 궤적이 많다.
- 찌르기는 보조.

## 블록·응수

- 칼날 옆면으로 받아 흘린다.
- 몸을 비켜 궤적을 비우고 베기로 응수한다.

## 풋워크

- 전진 스텝으로 베기에 체중을 싣는다.

## 타이밍

- 베기 회수 구간이 빈틈이다.
- 한 번의 큰 베기 뒤 연속 동작으로 잇는다.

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
A at(-0.825, 0)
B at(0.825, 0)
```

실행 가능한 검격 어휘(엔진 지원, 위 선언과 함께 실행 검증됨):

```
A | guard(ready) | cut_down(target=head, blade=0.8, dur=0.34, step=0.2)
B | parry(contact=mid_blade, delay=0.09) | strike(target=torso, arc=diagonal, blade=0.8, dur=0.32)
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
- 칼날 끝 구간 베기는 contact 판정과 별개다. 블록 쪽 접촉 param만 lint 대상이다.

## 상대 유파 대응

- 폴란드 사브르 상대: 회전 궤적 대 직선 베기 대결이 된다.
- 탈와르 상대: 같은 곡도 계열이라 거리·박자 대결이 된다.
