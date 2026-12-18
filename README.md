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
```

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
A at(-1.2, 0)
B at(1.2, 0)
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
- Choreo 현재 프로토타입은 DSL 부분집합만 파싱한다. `strike`/`block` 같은
  검격 동사는 아직 엔진 미지원이며 `unsupported`로 반환된다. 각 SKILL.md의
  DSL 예시는 목표 문법과 현재 파싱 가능한 선언을 구분해 표기한다.
- 물리 다이얼(realistic/cinematic/cartoon)로 불가능한 연출의 정도를 조절한다.
  lint는 막는 게 아니라 위반 정도를 수치로 보여주는 것이 기본이다.
