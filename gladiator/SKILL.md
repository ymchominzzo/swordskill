# gladiator — 검투 스킬 (검+방패, 검 쥔 채 박투)

짧은 검(글라디우스)과 큰 방패(스쿠툼)를 들고, 방패 뒤에서 찌르고
방패로 밀고 검 쥔 손 그대로 주먹·팔꿈치·몸통으로 부딪치는 유파.
검술과 박투의 경계가 없는 것이 특징이다.

변형: 그물과 삼지창을 드는 레티아리우스(net_cast + 긴 thrust),
곡검과 작은 방패의 트라키아식 등 장비 조합으로 갈린다. 장비는
`attach`로 선언하고, 변형은 선언 조합으로 표현한다.

연출·시뮬레이션용 동작 어휘이며 실전 효능을 보장하지 않는다.
판정 수치는 Choreo 엔진의 2D 근사와 가정 상수 기반이다.

## 자세

- 방패 가드(shield_guard): 방패를 몸 앞에 세우고 검은 방패 옆에 숨긴다.
  상대는 검 궤적을 읽을 수 없다.
- 몸을 낮추고 방패 뒤에 웅크린 실루엣이 기본값. 전진은 방패부터.

## 공격 궤적

- 방패 뒤 찌르기: 방패 가장자리 너머로 짧게 찌르고 즉시 숨는다.
  `thrust(blade=0.5)`처럼 짧은 칼날 선언이 그림에 맞는다.
- 폼멜 타격(pommel): 검 쥔 손 그대로 자루 끝으로 친다.
  엔진 기본 리치 가정 0.80m. 근거리 전용.
- 방패 밀기(shield_bash): 방패 면으로 몸통을 밀어 균형을 무너뜨린다.
  리치 가정 0.70m, `step=`으로 체중을 실어야 닿는다.
- 몸싸움(grapple): 검 쥔 채 상대 팔·어깨를 잡아 끌어당기거나 넘어뜨리는
  그림. 리치 가정 0.60m로 가장 짧다.
- 그물 투척(net_cast, 레티아리우스 변형): 그물을 던져 상대 움직임을
  묶는 그림. 리치 가정 2.2m. 삼지창은 `thrust(blade=1.8)`로 선언한다.

## 블록·응수

- 방패 블록(shield_block): 베기를 방패 면으로 받는다. 접촉 param
  shield=0.35로, 칼날 중간 블록보다 지렛대 여유가 있는 것으로 판정된다.
- 블록에서 멈추지 않는다. 방패로 받는 같은 박자에 폼멜·방패 밀기·
  찌르기 중 하나로 응수하는 것이 이 유파의 문법이다.
- 칼날로 받는 블록은 보조 수단이다. 방패가 있는데 칼끝으로 받으면
  접촉 경고가 뜨는 것이 정상 판정이다.

## 풋워크

- 짧은 전진 스텝으로 방패 간격을 유지한다. 크게 뛰지 않는다.
- 상대 궤적을 방패로 받은 뒤 사선으로 한 걸음 들어가 몸싸움 거리로
  좁히는 것이 기본 진입이다.

## 타이밍

- 상대 베기가 방패에 닿는 순간이 응수 타이밍이다.
- 근접 박투(pommel/shield_bash/grapple)는 전부 `step=` 진입이
  선행돼야 한다. 검 간격에서 그대로 쓰면 miss 판정이다.

## Choreo DSL 예시

실행 가능한 어휘(엔진 지원, 상대 개체 선언 필요):

```
physics preset=realistic
actor G = biped(mass=85, scale=1.0)
actor D = biped(mass=80, scale=1.0)
prop gladius = rigid(mass=0.8)
prop scutum = rigid(mass=6.0)
prop longsword = rigid(mass=1.5)
attach(gladius, G.hand_r)
attach(scutum, G.hand_l)
attach(longsword, D.hand_r)
G at(-0.8, 0)
D at(0.8, 0)
D | guard(vom_tag) | strike(target=torso, arc=diagonal, blade=1.1, dur=0.35)
G | shield_block(contact=shield, delay=0.08) | pommel(target=face, step=0.6, dur=0.25)
D | parry(contact=mid_blade, delay=0.10)
G | shield_bash(target=torso, step=0.7, dur=0.30)
D | parry(contact=tip, delay=0.05)
```

레티아리우스 변형 선언:

```
prop net = rigid(mass=2.0)
prop trident = rigid(mass=2.5)
attach(net, G.hand_l)
attach(trident, G.hand_r)
G | net_cast(target=torso, dur=0.45)
D | parry(contact=mid_blade, delay=0.20)
G | thrust(target=torso, blade=1.8, dur=0.35)
D | parry(contact=forte, delay=0.10)
```

## lint 주의점

- 근접 거리: pommel 0.80m, shield_bash 0.70m, grapple 0.60m는
  전부 검 간격보다 짧다. `step=` 진입 없이 쓰면 miss가 정상 판정이다.
- 접촉 지점: shield_block은 contact=shield(param 0.35)가 기본값이다.
  방패 대신 칼끝(param 0.95)으로 받으면 접촉 경고 + 관통이 기록된다.
- 관통: 방패 블록이 늦으면(delay > dur) 베기 관통이 그대로 남는다.
  방패는 미리 세워져 있어야 한다는 그림과 같은 판정이다.
- 장비 선언: 방패·그물·삼지창은 `attach`로 붙여야 개체 도구 목록에
  남는다. 선언 없는 장비 동작은 그림 설명으로만 존재한다.

## 상대 유파 대응

- HEMA 상대: 롱소드 리치가 길다. 방패로 베기를 받고 몸싸움 거리로
  좁히는 그림이 기본이다. 칼날 접촉 싸움(빈덴)에 응하지 않는다.
- 검도 상대: 타격이 빠르고 직선적이다. 방패로 받고 폼멜·방패 밀기로
  응수한다.
- 펜싱 상대: 찌르기가 가볍다. 방패 면으로 흘리고 전진으로 간격을
  무너뜨린다.
- 크라브 마가 상대: 무장해제와 탈출을 노린다. 붙잡히기 전에 방패
  밀기로 거리를 다시 만든다.
