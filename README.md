# swordskill

검술 유파별 동작 어휘를 에이전트 스킬로 정의한 공개 레포. 2026-12-22에 무기·맨몸 11종, 2026-12-24에 맨몸·무술 6종을 더해 **38개 `SKILL.md`**를 세 직군으로 묶는다.
심판은 [Choreo MCP](https://github.com/ymchominzzo/choreo)가 맡는다.
Choreo는 동작 설계 언어 엔진으로, 개체·부착 계층·충돌 운동량·lint(관통/접촉 지점/인과 순서)를 결정론적으로 판정한다.

**레포 이름은 `swordskill` 그대로 유지한다(호환).** 법적 고지 `WK-LIC-20261221-01`과 `film-pipeline-mcp`가 이 레포 이름을 그대로 참조하므로, 검술 외 무기·맨몸 17종이 추가된 뒤에도 이름을 바꾸지 않는다.

## 구조 — 38 SKILL.md (검술·공통 21 / 무기·하이브리드 4 / 맨몸·무술 13)

```
swordskill/
  [검술·공통 21]
  kendo/SKILL.md     검도
  fencing/SKILL.md   펜싱 (포일/에페/사브르 공통 원리)
  iaido/SKILL.md     거합
  hema/SKILL.md      중세·르네상스 유럽 검술 (롱소드 중심)
  krav-maga/SKILL.md 크라브 마가 (무기 방어·무장해제·근접·탈출, 연출용)
  gladiator/SKILL.md 검투 (검+방패, 검 쥔 채 박투, 그물/삼지창 변형)
  chinese-jian/SKILL.md    중국 검술 (젠)
  chinese-dao/SKILL.md     중국 도술 (다오)
  taiji-jian/SKILL.md      태극검
  german-longsword/SKILL.md  독일 롱소드 (리히테나워, hema와 구분)
  italian-longsword/SKILL.md 이탈리아 롱소드 (피오레)
  spanish-destreza/SKILL.md  스페인 데스트레자
  rapier/SKILL.md          레이피어
  haedong-geomdo/SKILL.md  해동검도
  joseon-sebeop/SKILL.md   조선 세법 (무예도보통지 검법)
  polish-saber/SKILL.md    폴란드 사브르
  kilij/SKILL.md           킬리치 (터키 곡도)
  talwar/SKILL.md          탈와르 (인도 곡도)
  krabi-krabong/SKILL.md   크라비 크라봉 (태국)
  kali-dual/SKILL.md       칼리 쌍무기 (필리핀, 쌍단검/쌍막대)
  motion-chain/SKILL.md    공통 기구학 — 운동 사슬·그립·칼집 클리어런스 잠금

  [무기·하이브리드 4]  (2026-12-22)
  sword-shield/SKILL.md  검방술 (검 + 방패 이중 도구)
  polearm/SKILL.md       창술 (장병기: 창·폴암)
  bayonet/SKILL.md       총검술 (소총 + 총검 · 사격 ↔ 근접 전환)
  firearms/SKILL.md      사격술 (권총·카빈·산탄총)

  [맨몸·무술 13]  (2026-12-22 / 2026-12-24)
  unarmed/SKILL.md       일반격투 (무기 없음 · 타격·클린치, 가라데 프리셋 포함)
  boxing/SKILL.md        복싱
  taekwondo/SKILL.md     태권도
  wushu/SKILL.md         우슈
  bjj/SKILL.md           주짓수·그래플링 (저오클루전 AI 영상 제약형)
  wing-chun/SKILL.md     영춘권
  jeet-kune-do/SKILL.md  절권도
  dutch-kickboxing/SKILL.md 네덜란드 킥복싱 (타이트 가드·로우킥 피니시)
  lethwei/SKILL.md       레트웨이 (9무기·헤드버트)
  pencak-silat/SKILL.md  펜칵 실라트 (저자세·각도 진입·쓸기)
  capoeira/SKILL.md      카포에라 (징가·회피 아크·회전 발차기)
  judo/SKILL.md          유도 (그립·메치기·낙법)
  martial-arts-tricking/SKILL.md 마샬아츠 트리킹 (셋업·회전축·착지)
```

쌍검류 보류 해제 (2026-12-18): Choreo 엔진에 다중 얽힘 판정이
들어가 양손 궤적을 같은 시간축에서 동시 판정한다
(`dual_strike`, `parry(hand=left|right)`, `at(t)` 절대 시각,
연쇄 블록 간격, 표적 전환). kali-dual 스킬 추가됨.

레포는 하나, 로드는 따로 한다. 에이전트 둘이 각자 다른 유파 폴더의
`SKILL.md`만 읽으면 서로 다른 검술로 공방할 수 있다.

## 사용법 — 두 에이전트 공방

1. Choreo MCP 서버를 두 에이전트 모두에 연결한다. 서버는 하나면 된다.
   판정(lint)은 서버가 하므로 어느 쪽이 호출해도 같은 결과가 나온다.
2. 에이전트 A는 `kendo/SKILL.md`, 에이전트 B는 `fencing/SKILL.md`를 로드한다.
3. 장면을 선언한다. 개체 질량·위치, 칼 부착, 물리 다이얼을 정한다.

```
physics preset=realistic
lens standard35
actor A = biped(mass=70, scale=1.0)
actor B = biped(mass=70, scale=1.0)
prop swordA = rigid(mass=0.5)
prop swordB = rigid(mass=0.5)
attach(swordA, A.hand_r)
attach(swordB, B.hand_r)
A at(-0.95, 0)
B at(0.95, 0)
```

4. 번갈아 수를 둔다. 한 수가 끝나면 상대는 `inspect`로 궤적·접촉·lint 결과를
   읽고 다음 수를 정한다. 차단 오류(관통 등)가 나오면 그 수는 롤백되고,
   둔 쪽이 수정해서 다시 제출한다.
5. `export`로 타임라인 JSON과 렌즈 투영 프레임을 뽑아 프리비즈·영상 생성
   레퍼런스로 쓴다.

### Choreo MCP 도구 12개

`eval`, `check`, `inspect`, `tx`, `export`, `vector_layer_presets`, `vector_layers_lint`,
`vector_layers_eval`, `vector_layers_compile`, `action_blocking_lint`, `action_blocking_compile`,
`choreo_previz_bundle`.
`eval`/`check`는 결투 DSL, `action_blocking_lint`/`action_blocking_compile`은 `action_blocking` 선언(verdict/1),
`choreo_previz_bundle`은 무상태 3D 프리비즈 번들(ControlNet 가이드 PNG + BVH)을 맡는다.

### 좌표·카메라 규약 (`camera_convention`)

예시 좌표는 월드 좌표(x·y·z, m, y=위)이고 카메라는 **+z를 본다**(기본 `(0,2,-20)`, `zc<=0.01`은 `behind_camera`).
화면 좌우는 `camera_convention`이 정한다:

- `legacy` — `engine.export`/`engine.project`/`engine.build_frames` 기본. +x = 화면 오른쪽(좌우 반전 거울상).
  이 팩 예시의 `A at(-0.95)`는 legacy에서 화면 왼쪽이다.
- `physical` — `controlnet_export`·`previz_bundle`·`previz_3d`(BVH) 기본. 물리 핀홀 카메라(좌우 비반전,
  GNM +x=인물 왼쪽 유지). 같은 장면이 legacy와 좌우 거울이 되어 `A at(-0.95)`는 physical에서 **화면 오른쪽**에 온다.

새 3D/ControlNet 작업은 `physical` 고정을 권장한다.

### `blade=N` → `blade_tip` → 공유 Z-버퍼 칼날 (1홉 브리지)

- 2D 결투 DSL의 `blade=N`은 칼날 길이(m)·리치 가산 스칼라다(유파별 0.15~1.8, 창 `spear` 2.5).
- 3D에서는 `gnm_bridge.default_links(side='right', blade_length_m=N)`로 `gnm-pose-track/1`에
  `blade_tip` 링크(`hand`·`aim`·`length_m`)를 만들면, `choreo_previz_bundle`/`controlnet_export`가
  손 관절→칼끝 원기둥 캡슐(기본 반지름 0.02m, `blade_radius_m`로 조정)을 **공유 Z-버퍼**에 자동 래스터화한다.
  `render_blade_layer_occluded_png`는 앞 엔티티(예: 앞사람 몸통)가 가린 칼날 픽셀을 지운 별도 블레이드 레이어를 낸다.
- `blade={start,end,radius_m}`(엔티티-로컬 GNM 월드 좌표, `offset`은 래스터 시 가산)와 `blade=N`은 다른 층이다 —
  전자는 3D 직접 지정, 후자는 2D 결투 DSL 스칼라.

### 회전 채널·가림

- `gnm-pose-track/1`의 `local_rotations_xyzw`·`world_rotations_xyzw`(단위 쿼터니언 xyzw, 관례
  `world_aligned_local`, 뼈축 둘레 roll/twist 보존, **클램프 없음**)에 위치만으로는 안 보이는 그립의
  엄지 방향·칼날(edge) 방향(손 관절 뼈축 로컬 축 2 롤)이 남는다. BVH `rotation_source`는
  `native_local_rotations` | `reconstructed_from_positions`.
- 다중 인물 가림: `choreo_previz_bundle` 기본 `mask_occluded=True`·`occlusion_margin_m=0.12`(m)가
  앞 엔티티가 가린 키포인트를 `None`으로 지우고, `blade_layer`(또는 `render_blade_layer_occluded_png`)가
  앞사람 뒤 칼날을 잘라낸다.

## 규칙

- 각 SKILL.md의 동작 어휘는 공개된 검술 원리를 동작 패턴으로 추상화한 것이다.
  특정 저작물의 문장·도판을 옮기지 않는다.
- 실전 효능을 보장하지 않는다. 이것은 연출·시뮬레이션용 동작 어휘다.
- Choreo 엔진은 검격 어휘 `strike`/`thrust`/`draw_cut`/`cut_down`/`riposte`,
  근접 박투 `punch`/`elbow`/`knee`/`pommel`/`shield_bash`/`grapple`/`net_cast`,
  창 `spear`, 방어 `parry`/`versetzen`/`deflect`/`shield_block`/`disarm`,
  자세 선언 `stance`/`guard`/`chiburi`/`noto`/`winden`/`clinch`/`escape`/
  `shield_guard`/`ready`를 파싱·실행한다. 발차기(`kick`)·사격(`shoot`)은 결투 DSL이 아니라
  choreo `action_blocking` 선언(`validate_blocking`)의 어휘다. 근접 어휘는 자체 리치 기본값
  (elbow 0.50m 등)이 있어 `step=` 진입 없이는 miss로 판정된다. 판정은 2D 근사와 가정 상수(몸 반폭 0.25m, 팔 리치 0.7m 등)
  기반이며 실측이 아니다. 미지원 문법은 `unsupported`로 반환된다.
- 물리 다이얼(realistic/cinematic/cartoon)로 불가능한 연출의 정도를 조절한다.
  lint는 막는 게 아니라 위반 정도를 수치로 보여주는 것이 기본이다.

## 검증 (2026-12-18 실행)

Choreo 엔진 `test_duel.py`로 두 매치를 실제 실행한 결과. 가정 상수 기반
2D 근사이며 실전 판정이 아니다. 상세는 `examples/matches.md`.

| 매치 | 교환 | lint 결과 |
|---|---|---|
| kendo vs fencing | 머리 베기→포르테 빠라드, 리포스트→중간 블록, 손목 베기→칼끝 블록 | 앞 2교환 관통 0m PASS, 칼끝(param 0.95) 블록은 접촉 경고 + 관통 0.060m FAIL |
| iaido vs hema | 발도 베기→늦은 버셋젠, 찌르기→블록, 내려베기→포르테 블록, 베기→늦은 블록 | 발도 베기 관통 0.240m FAIL(블록 지연 0.30s > 베기 0.22s), 중간 2교환 PASS, 마지막 관통 0.150m FAIL |
| gladiator vs hema | 롱소드 베기→방패 블록, 폼멜→중간 블록, 방패 밀기→칼끝 블록, 찌르기→방패 블록, 몸싸움→중간 블록 | 방패 블록 2회 관통 0m PASS, 칼끝(param 0.95) 블록 접촉 경고 + 관통 0.015m FAIL |
| krav-maga vs kendo | 머리 베기→전완 디플렉트, 팔꿈치(진입 없음), 손목 베기→무장해제, 무릎(진입)→중간 블록 | 디플렉트·무장해제 관통 0m PASS, 진입 없는 팔꿈치는 리치 0.50m < 간격 1.9m miss FAIL |

2026-12-18 추가 13종(chinese-jian, chinese-dao, taiji-jian,
german-longsword, italian-longsword, spanish-destreza, rapier,
haedong-geomdo, joseon-sebeop, polish-saber, kilij, talwar,
krabi-krabong)은 각 SKILL.md의 DSL 예시(선언+검격 어휘)를 엔진으로
실행해 `unsupported=[]`, 전 교환 관통 0m PASS를 확인했다.

### 검증 (2026-12-22 실행) — 32종

swordskill 레포에는 자체 스크립트가 없다(마크다운 스킬 팩). README가 심판으로 선언한 Choreo 엔진으로 32종 전부를 검증했다:
`engine.parse`/`engine.evaluate`(결투 DSL) + `action_blocking.validate_blocking`(사격·발차기 선언, verdict/1).

| 구분 | 대상 | 결과 |
|---|---|---|
| 신규 10종 결투 DSL (unarmed, sword-shield, polearm, bayonet, boxing, wushu, bjj, wing-chun, jeet-kune-do, taekwondo 보조) | SKILL.md 선언+action 블록 | 전부 `passed=True`, `unsupported=[]`, 관통 0m, lint error 0·warning 0 |
| 신규 5종 액션 블로킹 선언 (firearms, bayonet, taekwondo, bjj, jeet-kune-do) | JSON 선언 | 전부 `passed=True`, error 0·warning 0 |
| 신규 1종 (firearms) | 사격 구간 | 결투 DSL에 사격 verb가 없어 액션 블로킹 선언으로만 검증 |
| 기존 21종 | 변경 없음 | 전후 기록 동일 (회귀 0) — 12-18 결과 그대로(kendo·fencing·iaido·hema의 action 조각은 상대 배우 미선언, gladiator·kali-dual·krav-maga는 의도된 관통 예시) |
| Choreo 테스트 스위트 | `test_*.py` 18개 | 18/18 OK (엔진·린터 미변경 확인) |

### 검증 (2026-12-24 실행) — 38종

| 구분 | 대상 | 결과 |
|---|---|---|
| 신규 6종 결투 DSL (dutch-kickboxing, lethwei, pencak-silat, capoeira, judo, martial-arts-tricking 보조) | SKILL.md 선언+action 블록 | 전부 `passed=True`, `unsupported=[]`, 관통 0m, lint error 0·warning 0. frame 0 가시 2/2, 카메라 `(0,2,-20)`(−z에서 +z를 봄), 3D `at(x,0,0)` 좌표 |
| 신규 6종 액션 블로킹 선언 | JSON 선언 | 전부 `passed=True`, error 0·warning 0 |
| 기존 32종 | 변경 없음 | 전후 기록 동일 (회귀 0) — 12-22 결과 그대로(4개 기존 예시는 의도된 unsupported/관통) |

## 운동 사슬·그립·칼집 클리어런스 잠금 (2026-12-21)

유파 공통으로 생성 전에 잠그는 기구학 규칙은 `motion-chain/SKILL.md`에 모았다.
어느 유파 `SKILL.md`를 로드하든 함께 확인한다.

- **골반 구동 운동 사슬**: 회전 속도·힘 정점이 `골반(pelvis) → 어깨(shoulders) → 팔(arm) → 칼끝(blade tip)` 순서로 순차 전달되도록 구동·리타이밍한다. 손목·팔만 휘두르는 가벼운 칼질을 막는다.
- **포즈 시트 실루엣·그립 잠금**: 임팩트/피크 포즈에서 어깨–팔–칼끝 일직선(팔꿈치 붕괴 방지), 엄지 방향·칼날(edge) 방향·왼손 칼집 고정을 생성 전에 잠근다.
- **칼집 클리어런스(Scabbard Clearance)**: 베기 동작 시작 전에 칼날이 칼집에서 완전히 빠져나왔는지 확인한다(관통·클리핑 방지).
- **프레임·타이밍 검수**: 24fps 1프레임(약 0.017초) 창의 팔꿈치 스냅백 같은 순간 꺾임, 그립 연속성, 운동 사슬 순서를 프레임 단위로 확인한다.
- Choreo 대응: `prompt_compile`의 `motion_chain` 린트(`motion_chain_wrist_driven`, `motion_decompose_distal_only` 등)와 `keyframe_loop`(프리비즈→키프레임 역추출 루프)가 같은 어휘를 쓴다. `choreo/README.md`의 "운동 사슬·프리비즈→키프레임 역추출 루프" 절 참고.

## 확장 (2026-12-22): 무기·하이브리드 4 + 맨몸·무술 7 = 11종

기존 21종(검술·공통)에 11종을 더해 32종이 됐다. 새 11종도 기존 유파와 같은 `SKILL.md` 형식을 따른다(자세·궤적·방어·풋워크·타이밍·Choreo DSL 예시·lint 주의점·상대 유파 대응 · 한국어).

| 폴더 | 국문명 | 핵심 어휘·잠금 규칙 |
|---|---|---|
| `unarmed/` | 일반격투 | 무기·그립 없음. 접촉점(주먹·팔꿈치·무릎·정강이). `골반→어깨→힙→팔다리` 운동 사슬, 가드·클린치·거리, 질량 비례 반동, 무기 소환·드리프트 금지. **가라데(karate) 프리셋 포함**(직선 정권·낮은 자세·기합·스냅, 별도 파일 없음) |
| `sword-shield/` | 검방술 | 우세손 검 + 반대손 방패 이중 도구. 방패 가드·디플렉트·밀기(`shield_bash`) 벡터와 도구 독립 추적, 방패의 가슴·얼굴 클리핑·실루엣 가림 금지, 그립 연속성 |
| `polearm/` | 창술 | 장병기 긴 리치(`thrust(blade=1.7~1.8)`, `spear` verb 2.5m). 두 손 미끄럼 그립(앞 안내손·뒤 동력손), 지렛대 반동·찌르기/쓸어치기/걸기 전환, 벽·복도·기둥 클리어런스 |
| `bayonet/` | 총검술 | 사격 ↔ 근접 모드 전환(사격 자세·총검 자세·전환 키프레임). 총열 사선 연속성·진영 분리, 스톡/앞몸통 두 손 그립, `attach(bayonet, rifle)` |
| `firearms/` | 사격술 | 권총·카빈·산탄총 기본기. 보어 축·`손목→팔꿈치→어깨→몸통` 반동 사슬, 진영 분리·사선 차단(아군 오사 금지), 실물 스케일 탄피·방출 방향(주먹만 한 탄피 금지), 재장전·불발(탭–랙) 키프레임, 무기 순간이동·복제 금지 |
| `boxing/` | 복싱 | 하이 가드·필리 셀, 잽–크로스–훅–어퍼컷, 위빙·슬리핑, 턱 고정, `골반→어깨→주먹` 스냅 반동, 피벗 풋워크 |
| `taekwondo/` | 태권도 | 긴 사거리 발차기(앞·돌려·옆·뒤·회전), 지지발 피벗·힙 턴오버, 체임버–익스텐드–리체임버 사이클, 공중 기술 균형·착지 경고 |
| `wushu/` | 우슈 | 낮은 자세(활보·마보·허보·부보), 원형 궤적 권·장, 몸통 토크, 넓은 실루엣 가독성 |
| `bjj/` | 주짓수·그래플링 | **저오클루전 AI 영상 제약형**: 바닥 완전 얽힘 금지(분신·팔다리 복제·몸통 병합 방지). 스탠딩 클린치·싱글렉/더블렉 태클 진입, **2-앵커 실루엣 분리**·옷 색 대비 |
| `wing-chun/` | 영춘권 | 좁은 중심선 가드·세로 연쇄직권(양손 교대), 삼각보, 전완·손목 교착(치사오) 연속성과 손 교체 금지(phantom hand swap 방지) |
| `jeet-kune-do/` | 절권도 | 강한 쪽 리드 스탠스, 끊는 스톱킥(`oblique kick`)·손끝 찌르기, 끊는 타이밍(상대 시작 순간), 끊는 리듬의 한 번 폭발 진입 + 즉시 이탈, 제로 윈드업 |

검증 레이어 안내(2026-12-22): Choreo 결투 DSL(`engine.py`)은 검격·근접 어휘(`punch`/`elbow`/`knee`/`grapple`/`clinch`/`shield_block`/`shield_bash`/`thrust`/`strike`, 창 `spear` 등)를 파싱하지만
**발차기(`kick`)·사격(`shoot`) verb는 없다**(`unsupported`로 반환). 그래서 발차기·사격·총검 전환 구간은 choreo `action_blocking` 선언(`validate_blocking`, verdict/1)으로 검증한다(진영 `faction`, 인물 고정, 근접 접촉 거리 0.5~1.0m, 오사 차단, off-hand 고정, 과장 트리거, 물리 인과 3박자).
해당 5종(firearms·bayonet·taekwondo·bjj·jeet-kune-do)과 2026-12-24 추가 6종(dutch-kickboxing·lethwei·pencak-silat·capoeira·judo·martial-arts-tricking)은 `SKILL.md`에 JSON 선언 예시를 함께 둔다.

## 확장 (2026-12-24): 맨몸·무술 6종 = 38종

기존 32종에 맨몸·무술 6종을 더해 38종이 됐다(검술·공통 21 / 무기·하이브리드 4 / 맨몸·무술 13). 새 6종도 기존 유파와 같은 `SKILL.md` 형식을 따른다(자세·궤적·방어·풋워크·타이밍·Choreo DSL 예시·action_blocking JSON·lint 주의점·상대 유파 대응 · 한국어).

| 폴더 | 국문명 | 핵심 어휘·잠금 규칙 |
|---|---|---|
| `dutch-kickboxing/` | 네덜란드 킥복싱 | 하이 타이트 가드·전진 압박. 잽–크로스–훅 뒤 반대쪽 하드 로우킥(`hook→low kick`, `cross→hook→low kick`) 피니시, 클린치 무릎 진입. 주먹만 쓰는 복싱과 구분 |
| `lethwei/` | 레트웨이 | 맨손·테이핑, 9무기(양손·양팔꿈치·양무릎·양정강이·머리). 목덜미 클린치 팔꿈치·무릎, 0.5~0.75m 포켓 헤드버트, 낮은 접지·질량 비례 반동. 무에타이(8무기)·복싱과 구분 |
| `pencak-silat/` | 펜칵 실라트 | 낮은 `sikap pasang`·8방향 `langkah`, 손바닥 `tampar`·팔꿈치 `sikut`, inside-angle trapping(`kontrol`), `sapu` 쓸기 테이크다운. 손 교체 금지, 선택 단검 한 자루는 `prop`/`attach` 선언 시만. 영춘권·칼리 쌍무기와 구분 |
| `capoeira/` | 카포에라 | 연속 `ginga` 스웨이, `esquiva`/`negativa` 낮은 회피, `meia lua de compasso`·`armada` 회전 발차기, `au`/`macaco` 아크로바틱은 모멘텀 연결 시만. 손짚기·착지 프레임 필수 |
| `judo/` | 유도 | 스탠딩 그립 `kumi-kata` → `kuzushi` → `tsukuri` → `kake`. `seoi-nage`·`osoto-gari`·`uchi-mata`, 낙법 `ukemi` 피니시. 바닥 얽힘 금지(주짓수와 구분) |
| `martial-arts-tricking/` | 마샬아츠 트리킹 | 셋업 스텝/피벗 → 회전축 → 이륙 → `540 kick`/`720 kick`/`corkscrew` → 착지 회복 → 다음 타격 모멘텀 전달. 과장은 하드 차단 아닌 경고·`physics preset` 다이얼(P0~P4) |

## 8종 혼합 거리 전환표 (2026-12-24)

여러 맨몸 유파를 한 컷에 섞을 때는 한 프레임에 모든 스타일을 우겨 넣지 말고, 거리 단계를 한 번에 하나씩 넘긴다.
각 단계의 대표 유파가 그 거리의 주인이 되고, 다음 단계로는 전환 동작(`langkah`·쓸기·그립·착지)을 명시한 프레임을 거쳐 넘어간다.

| 거리 단계 | 대표 유파 | 그 거리의 주 동작 | 다음 단계로 넘기는 전환 | 피해야 할 혼합 |
|---|---|---|---|---|
| 원거리 타격 | `taekwondo` | 체임버–익스텐드–리체임버 발차기, 지지발 피벗 | 사선 스텝으로 중거리 진입 또는 이탈 | 중거리 주먹 콤보와 같은 박자에 섞기 |
| 중거리 압박 | `dutch-kickboxing`, `boxing` | 하이 가드·잽–크로스–훅, 반대쪽 로우킥 피니시 | 로우킥 후 스텝 인/아웃, 클린치 진입 | 복싱 가드 없이 회전 발차기를 바로 시도 |
| 저자세 진입/회피 | `pencak-silat`, `capoeira` | `sikap pasang`/`langkah` 사선 진입, `ginga`/`esquiva`/`negativa` | 쓸기·트래핑 후 클린치/메치기, 착지 후 `ginga` 복귀 | 두 유파의 낮은 자세를 한 프레임에 겹치기 |
| 클린치/9무기 | `lethwei` | 목덜미 그립, 팔꿈치·무릎·헤드버트 포켓 공방 | 그립을 끊고 원거리로 빠지기 또는 그립 유지한 채 메치기 | 클린치 안에서 긴 발차기·회전 기술 |
| 그립/메치기 | `judo` | `kumi-kata` → `kuzushi` → `tsukuri` → `kake`, 낙법 피니시 | 던진 뒤 낙법 확인·스탠딩 복귀(바닥 얽힘 금지) | 던지기와 바닥 얽힘을 한 컷에 연결 |
| 공중 회전/피니시 | `martial-arts-tricking` | 셋업 스텝→축 설정→`540`/`720`/`corkscrew`→착지 | 착지 후 다음 셋업·피니시 타격으로 모멘텀 전달 | 셋업·착지 없이 공중에서만 기술 이어 붙이기 |

## 추적·컴파일·검수 경계 (2026-12-18 보강)

- 생성 전 판정(choreo)과 생성 후 검수(framecheck 색상 마스크 프록시)는 다른 층이다. 접촉 타이밍·관통의 의미 판정은 사람 눈 구간이며, 자동 재생성 루프가 아니다.
- 공통: `trace/1` ID(`beat:>shot:>dsl:>frame:>check:`)로 단계 연결, `line`은 힌트일 뿐이다. 재현 메타데이터에는 모델·시드와 함께 스킬 팩 커밋 해시(`skill_packs: repo@<40자리 hex>`)를 기록하고 canvaslint가 검사한다.
- 선언→프롬프트 번역은 choreo `prompt_compile` 층이 맡고, 번역 손실은 `unsupported`로 기록한다. 생성 후 검수는 framecheck 프록시(팔레트·OCR·해상도·색상 마스크 접촉/관통/대형 점유)까지이며, 못 재는 구간은 `human_review`로 표시해 사람 눈이 메운다. 검출→재생성은 자동 루프가 아니라 결정 단계다.

## License

PolyForm Noncommercial License 1.0.0. Noncommercial use only.
Commercial use is permitted only with a K-Prompt purchase receipt and prior written permission from the copyright holder.
상업 이용은 k-prompt 구매 영수증이 있고 저작권자 서면 허가를 받은 경우에만 가능하다. See [LICENSE](LICENSE).
