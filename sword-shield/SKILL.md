# sword-shield — 검방술 스킬 (검 + 방패 이중 도구)

한 손(우세손)에는 검, 반대 손에는 방패를 들고, 방패 뒤에서 찌르고 방패 면·가장자리로 막고 미는 검방술.
검과 방패 두 도구의 궤적이 서로 독립이고, 방패는 가슴·얼굴에 붙지 않으며 실루엣을 가리지 않는다.

연출·시뮬레이션용 동작 어휘다. 실전 효능을 보장하지 않는다.
판정 수치는 Choreo 엔진의 2D 근사와 가정 상수 기반이다. `motion-chain/SKILL.md` 공통 잠금을 함께 확인한다.

## 자세 (이중 도구 정렬)

- 방패 가드(shield_guard): 방패를 몸 앞 15~25cm(팔 길이 절반)에 세우고 검은 방패 가장자리 옆·뒤에 숨긴다.
  방패 중심이 가슴·턱에 닿을 만큼 붙지 않는다(클리핑 방지).
- 실루엣: 방패는 얼굴을 가리지 않는다. 어깨 높이 아래, 무릎 위. 방패 면이 카메라 정면을 다 덮어 상체를 지우지 않는다.
- 우세손 검 그립: 엄지 방향·칼날(edge) 방향을 고정한다. 반대손 방패: 전완–방패 중심선이 손목과 한 줄이 되게 잡는다.

## 공격 궤적

- 방패 뒤 찌르기: 방패 가장자리 너머로 짧게 찌르고(`blade=0.6`) 즉시 방패 뒤로 숨긴다.
- 방패 밀기(shield_bash): 방패 면으로 몸통을 민다. 리치 0.70m, `step=`으로 체중을 싣는다.
  밀리는 방향은 방패 면의 법선(수직) 방향이다.
- 방패 가장자리 후려치기·폼멜(pommel): 근접 보조 타격. 리치 0.80m.
- **도구 독립 추적**: 방패가 검 궤적을 따라다니지 않고, 검도 방패 궤적을 복사하지 않는다.
  검(hand_r)과 방패(hand_l)는 각자 다른 손 본에 붙어 따로 움직인다.

## 방어·응수

- 방패 블록(shield_block, contact=shield): 베기를 방패 면으로 받는다. contact param 0.35가 기본값이다.
- 방패 디플렉트(deflect): 베기 궤적을 방패 면에 비스듬히(면 법선이 아니라 30~45° 기울여) 흘려 궤적을 옆으로 보낸다.
- 방패 밀기 벡터: 밀기는 상대 중심선을 향한 방패 면 법선 방향으로만 나간다. 옆으로 쓸듯 미는 궤적은 shield_bash가 아니다.
- 방패로 받은 같은 박자에 검으로 응수한다(shield_block → thrust/strike).
- 칼날로 받는 블록은 보조 수단이다. 방패가 있는데 칼끝으로 받으면 접촉 경고가 뜨는 것이 정상 판정이다.

## 그립 연속성·클리핑 금지

- 방패는 항상 왼팔 전완의 연장선에서 움직인다. 손목만 꺾어 방패를 얼굴 앞으로 끌어오지 않는다.
- **방패 클리핑 금지**: 방패 뒤면이 가슴·턱·어깨 안으로 파고들지 않는다.
  프레임마다 방패 뒤면과 몸통 사이 틈(전완 두께 이상)을 유지한다.
- **실루엣 가림 금지**: 방패가 내 얼굴·상대 얼굴을 덮는 프레임, 방패 면이 화면을 가득 채우는 프레임을 만들지 않는다.
- 3D 프리비즈에서는 `choreo_previz_bundle` 기본 `mask_occluded=True`·`occlusion_margin_m=0.12`(m)가
  앞 엔티티가 가린 키포인트를 `None`으로 지우고, `blade_layer`/`render_blade_layer_occluded_png`가
  앞 몸통 뒤 검날 픽셀을 지운다.
- 컷 안에서 그립이 뒤집히지 않는다(칼자루 엄지 방향·방패 손잡이 방향 고정).

## 풋워크

- 방패부터 전진한다. 짧은 전진 스텝으로 방패 밀기 거리까지 간격을 줄인다.
- 방패로 받은 뒤 사선 한 걸음으로 들어가 방패 밀기·찌르기 거리로 좁힌다.
- 이동은 선언된 것만(`over(...) move` / `movements`). 선언 없는 교차·회전 금지.

## 타이밍

- 상대 베기가 방패에 닿는 순간이 응수 타이밍이다.
- 방패 블록 delay는 공격 dur 안(예: 0.08s)에 둔다. 방패는 미리 세워져 있다.
- 같은 방패 손으로 연속 블록할 때 회복 간격 0.18s보다 짧으면 chain block 실패로 판정된다.

## Choreo DSL 예시

현재 파싱 가능한 선언:

```
physics preset=realistic
actor S = biped(mass=85, scale=1.0)
actor E = biped(mass=80, scale=1.0)
prop gladius = rigid(mass=0.8)
prop scutum = rigid(mass=5.0)
prop longsword = rigid(mass=1.5)
attach(gladius, S.hand_r)
attach(scutum, S.hand_l)
attach(longsword, E.hand_r)
S at(-0.75, 0)
E at(0.75, 0)
```

실행 가능한 어휘(엔진 지원, 위 선언과 함께 실행 검증됨):

```
E | stance(guard) | strike(target=torso, arc=diagonal, blade=1.1, dur=0.35)
S | shield_block(contact=shield, delay=0.08) | thrust(target=chest, blade=0.6, dur=0.28)
E | parry(contact=mid_blade, delay=0.10)
S | shield_bash(target=torso, step=0.7, dur=0.30)
E | parry(contact=mid_blade, delay=0.08)
S | thrust(target=chest, blade=0.6, dur=0.26)
E | parry(contact=forte, delay=0.09)
```

## lint 주의점

- 접촉 지점: `shield_block(contact=shield)` param 0.35가 기본이다. 칼끝(`contact=tip`, 0.95)으로 받으면 접촉 경고와 관통이 남는다.
- 관통: 방패 블록이 늦으면(delay > dur) 베기 관통이 그대로 남는다. 방패를 미리 세운다.
- 근접 거리: shield_bash 0.70m·pommel 0.80m는 간격보다 짧다. `step=` 진입이 필요하다.
- 장비 선언: 검·방패는 `attach`로 손에 붙여야 개체 도구로 남는다. 선언 없는 방패 동작은 그림 설명으로만 존재한다.
- 이중 도구: 한 손당 소품 하나(`attach(gladius, S.hand_r)`, `attach(scutum, S.hand_l)`). 같은 손에 두 도구를 붙이면 추적이 깨진다.
- 실루엣·클리핑 검수: 방패가 얼굴·몸통을 덮거나 가슴에 파고드는 프레임은 자동 lint가 아니라 프레임 눈 검수 항목이다.

## 상대 유파 대응

- HEMA(롱소드) 상대: 리치가 길다. 방패로 베기를 받고 몸싸움 거리로 좁힌다.
- 검도 상대: 빠르고 직선적이다. 방패 블록 뒤 방패 밀기로 응수한다.
- 펜싱 상대: 가벼운 찌르기다. 방패 면으로 흘리고 전진해 간격을 무너뜨린다.
- 일반격투(unarmed) 상대: 발차기·주먹으로 방패 위를 노린다. 방패를 내리지 않고 턱을 방패 뒤에 둔다.
