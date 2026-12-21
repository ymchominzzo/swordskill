# swordskill

검술 유파별 동작 어휘를 에이전트 스킬로 정의한 공개 레포.
심판은 [Choreo MCP](https://github.com/ymchominzzo/choreo)가 맡는다.
Choreo는 동작 설계 언어 엔진으로, 개체·부착 계층·충돌 운동량·lint(관통/접촉 지점/인과 순서)를 결정론적으로 판정한다.

## 구조

```
swordskill/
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

## 규칙

- 각 SKILL.md의 동작 어휘는 공개된 검술 원리를 동작 패턴으로 추상화한 것이다.
  특정 저작물의 문장·도판을 옮기지 않는다.
- 실전 효능을 보장하지 않는다. 이것은 연출·시뮬레이션용 동작 어휘다.
- Choreo 엔진은 검격 어휘 `strike`/`thrust`/`draw_cut`/`cut_down`/`riposte`,
  근접 박투 `punch`/`elbow`/`knee`/`pommel`/`shield_bash`/`grapple`/`net_cast`,
  방어 `parry`/`versetzen`/`deflect`/`shield_block`/`disarm`,
  자세 선언 `stance`/`guard`/`chiburi`/`noto`/`winden`/`clinch`/`escape`/
  `shield_guard`/`ready`를 파싱·실행한다. 근접 어휘는 자체 리치 기본값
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

## 운동 사슬·그립·칼집 클리어런스 잠금 (2026-12-21)

유파 공통으로 생성 전에 잠그는 기구학 규칙은 `motion-chain/SKILL.md`에 모았다.
어느 유파 `SKILL.md`를 로드하든 함께 확인한다.

- **골반 구동 운동 사슬**: 회전 속도·힘 정점이 `골반(pelvis) → 어깨(shoulders) → 팔(arm) → 칼끝(blade tip)` 순서로 순차 전달되도록 구동·리타이밍한다. 손목·팔만 휘두르는 가벼운 칼질을 막는다.
- **포즈 시트 실루엣·그립 잠금**: 임팩트/피크 포즈에서 어깨–팔–칼끝 일직선(팔꿈치 붕괴 방지), 엄지 방향·칼날(edge) 방향·왼손 칼집 고정을 생성 전에 잠근다.
- **칼집 클리어런스(Scabbard Clearance)**: 베기 동작 시작 전에 칼날이 칼집에서 완전히 빠져나왔는지 확인한다(관통·클리핑 방지).
- **프레임·타이밍 검수**: 24fps 1프레임(약 0.017초) 창의 팔꿈치 스냅백 같은 순간 꺾임, 그립 연속성, 운동 사슬 순서를 프레임 단위로 확인한다.
- Choreo 대응: `prompt_compile`의 `motion_chain` 린트(`motion_chain_wrist_driven`, `motion_decompose_distal_only` 등)와 `keyframe_loop`(프리비즈→키프레임 역추출 루프)가 같은 어휘를 쓴다. `choreo/README.md`의 "운동 사슬·프리비즈→키프레임 역추출 루프" 절 참고.

## 추적·컴파일·검수 경계 (2026-12-18 보강)

- 생성 전 판정(choreo)과 생성 후 검수(framecheck 색상 마스크 프록시)는 다른 층이다. 접촉 타이밍·관통의 의미 판정은 사람 눈 구간이며, 자동 재생성 루프가 아니다.
- 공통: `trace/1` ID(`beat:>shot:>dsl:>frame:>check:`)로 단계 연결, `line`은 힌트일 뿐이다. 재현 메타데이터에는 모델·시드와 함께 스킬 팩 커밋 해시(`skill_packs: repo@<40자리 hex>`)를 기록하고 canvaslint가 검사한다.
- 선언→프롬프트 번역은 choreo `prompt_compile` 층이 맡고, 번역 손실은 `unsupported`로 기록한다. 생성 후 검수는 framecheck 프록시(팔레트·OCR·해상도·색상 마스크 접촉/관통/대형 점유)까지이며, 못 재는 구간은 `human_review`로 표시해 사람 눈이 메운다. 검출→재생성은 자동 루프가 아니라 결정 단계다.

## License

PolyForm Noncommercial License 1.0.0. Noncommercial use only.
Commercial use is permitted only with a K-Prompt purchase receipt and prior written permission from the copyright holder.
상업 이용은 k-prompt 구매 영수증이 있고 저작권자 서면 허가를 받은 경우에만 가능하다. See [LICENSE](LICENSE).
