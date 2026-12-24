# motion-chain — 운동 사슬·그립·클리어런스 잠금 (전 유파 공통) 스킬

유파별 SKILL.md 위에 얹는 공통 기구학 잠금. 어느 유파든 칼을 뽑아 베기 전에
이 규칙을 먼저 잠근다. 실전 효능을 보장하지 않는다. 연출·시뮬레이션용 규칙이다.
Choreo `motion_chain.py`의 `motion_chain`·`keyframe_loop` 린트와 같은 어휘를 쓴다.

## 운동 사슬 (Kinematic Chain)

- 베기는 손목이 아니라 골반에서 시작한다. 회전의 속도·힘 정점이
  `골반(pelvis) → 어깨(shoulders) → 팔(arm) → 칼끝(blade tip)` 순서로
  순차 전달되도록 구동·리타이밍한다.
- 골반이 먼저 돌고, 어깨가 그 회전을 이어받고, 팔과 칼끝이 마지막에 도달한다.
  팔이나 칼끝이 골반보다 먼저 앞서면 손목·팔만 휘두른 것이고, 가벼운 AI 칼질이 된다.
- 임팩트(피크) 시점에는 어깨–팔–칼끝이 한 줄로 이어진다. 팔꿈치가 접히거나
  안쪽으로 무너지면 힘이 칼끝까지 전달되지 않는다.

## 생성 전 포즈 시트 실루엣 & 그립 잠금

포즈 시트(또는 시작·임팩트 키프레임)에서 아래를 먼저 잠그고 생성으로 넘어간다.

- 실루엣: 어깨·팔·칼끝의 일직선 정렬을 실루엣만으로 읽을 수 있어야 한다.
  임팩트/피크 포즈에서 팔꿈치 붕괴(접힘·꺾임) 없이 팔이 뻗은 선을 유지한다.
- 그립:
  - 칼자루를 쥔 엄지 방향을 고정한다. 휘두르는 도중 역수·반전이 일어나지 않는다.
  - 칼날(edge) 방향을 명시한다. 베는 방향과 칼날 면이 일치해야 한다.
  - 왼손 위치를 고정한다. 칼집 위(발도 전) 또는 칼자루(양손 그립) 중 하나로 못 박는다.
- **칼집 클리어런스(Scabbard Clearance)**: 베기 동작이 시작되기 전에 칼날이
  칼집에서 완전히 빠져나왔는지 확인한다. 뽑히기 전에 베기 궤적이 시작되면
  칼날이 칼집을 관통·클리핑한다. 발도류(`draw_cut`)는 뽑는 궤적이 끝난 뒤에
  베기 궤적이 이어진다.

## 프레임·타이밍 검수 체크포인트

- 프레임 단위로 타임라인을 훑어 정상 속도에서 안 보이는 순간 꺾임을 잡는다.
  예: 24fps 한 프레임(약 0.017초) 창에서 팔꿈치가 스냅백하는 경우.
- 칼집 클리어런스: 칼이 칼집에서 완전히 빠져나온 프레임과 베기 궤적이 시작되는
  프레임 사이에 겹침이 없어야 한다.
- 그립 연속성: 엄지 방향·칼날 방향·왼손 위치가 컷 안에서 뒤집히지 않는다.
- 운동 사슬 순서: 골반 회전이 먼저 시작되고 칼끝 도달이 마지막이다.
  프레임을 넘기며 어느 링크가 먼저 움직였는지 확인한다.

## Choreo DSL 예시

현재 파싱 가능한 선언:

```
physics preset=realistic
actor A = biped(mass=70, scale=1.0)
actor B = biped(mass=70, scale=1.0)
prop bladeA = rigid(mass=0.5)
prop bladeB = rigid(mass=0.5)
attach(bladeA, A.hand_r)
attach(bladeB, B.hand_r)
A at(-0.9, 0)
B at(0.9, 0)
```

실행 가능한 검격 어휘(엔진 지원, 위 선언과 함께 실행 검증됨):

```
A | stance(guard) | strike(target=torso, arc=diagonal, blade=0.75, dur=0.36, step=0.3)
B | parry(contact=mid_blade, delay=0.10) | thrust(target=chest, blade=0.75, dur=0.32, step=0.2)
A | parry(contact=forte, delay=0.09)
```

## 회전 채널·링크 정점 (Choreo `gnm-pose-track/1`)

- 체인 정점 시각은 `gnm_bridge.fk_track`이 남기는 `local_rotations_xyzw`·`local_angular_speeds`에서
  `motion_chain.link_peaks(track)`로 뽑아 `chain`에 그대로 넣는다. 월드 위치 속도로 뽑으면
  `motion_chain_wrist_driven` 오탐이 난다(루트 정지·부모 기여 혼입 — 실측 함정).
- 회전 채널은 `local_rotations_xyzw`·`world_rotations_xyzw`(단위 쿼터니언 xyzw, 관례
  `world_aligned_local`, 클램프 없음). 위치만으로는 알 수 없는 뼈축 둘레 roll/twist가 여기에 남는다 —
  "엄지 방향·칼날(edge) 방향 고정"을 손 관절 뼈축(로컬 축 2) 롤로, "왼손 칼집" 그립을 `hand` 관절로 표현한다.
- BVH(`previz_3d.export_bvh`)의 `rotation_source`는 `native_local_rotations`(네이티브 로컬 회전 직접) 또는
  `reconstructed_from_positions`(위치 최단호 복원, 트위스트 0). 트랙 회전 채널이 있으면 전자를 쓴다.
- 가림: `choreo_previz_bundle` 기본 `mask_occluded=True`·`occlusion_margin_m=0.12`(m)가 앞 엔티티가 가린
  키포인트를 `None`으로 지우고, `blade_layer`/`render_blade_layer_occluded_png`가 앞 몸통 뒤 칼날 픽셀을 자른다.

## lint 주의점

- 관통·접촉 지점·인과 순서는 유파 SKILL.md의 lint 주의점을 따른다.
- 운동 사슬 순서는 Choreo `motion_chain` 린트가 본다. chain 시각이
  `pelvis < shoulders < arm < blade_tip` 순으로 엄격히 증가하지 않으면
  `motion_chain_wrist_driven`으로 잡힌다.
- 분해 목록에 말단(손·손목·무기)만 있고 기본 요소(발/골반/팔)가 없으면
  `motion_decompose_distal_only`로 잡힌다.
- 칼집 클리어런스와 1프레임 스냅백은 생성 후 프레임 검수 항목이다
  (자동 검출이 아니라 사람 눈 체크포인트).
