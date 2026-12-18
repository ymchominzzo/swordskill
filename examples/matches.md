# 공방 매치 검증 기록 (2026-12-18)

Choreo 엔진 `test_duel.py` 실행 결과. 2D 근사, 가정 상수(몸 반폭 0.25m,
팔 리치 0.7m, 후미코미 +0.4m, 런지 +0.5m, 접촉 param forte=0.25/
mid_blade=0.5/tip=0.95/shield=0.35/forearm=0.45/wrist=0.35, 근접 리치
elbow=0.50/knee=0.65/pommel=0.80/shield_bash=0.70/grapple=0.60m) 기반. 실전 효능 판정이 아니다.

## 매치 1 — kendo(A) vs fencing(B), 간격 1.9m

| t(s) | 수 | 결과 |
|---|---|---|
| 0.42 | A 머리 베기(fumikomi, reach 2.25m) | B 포르테(param 0.25) 빠라드, 관통 0m |
| 0.85 | B 리포스트(lunge, reach 2.10m) | A 중간(param 0.5) 블록, 관통 0m |
| 1.25 | A 손목 베기(reach 1.85m) | B 칼끝(param 0.95) 블록 실패, 접촉 경고, 관통 0.060m |

## 매치 2 — iaido(C) vs hema(D), 간격 1.8m

| t(s) | 수 | 결과 |
|---|---|---|
| 0.22 | C 발도 베기(step 0.5, reach 1.95m, dur 0.22s) | D 버셋젠 지연 0.30s로 늦음, 관통 0.240m |
| 0.67 | D 찌르기(reach 1.80m) | C 중간 블록, 관통 0m |
| 1.17 | C 내려베기(step 0.5, reach 1.95m) | D 포르테 블록, 관통 0m |
| 1.70 | D 베기(reach 1.80m) | C 블록 지연 0.45s로 늦음, 관통 0.150m |

## 매치 3 — gladiator(G) vs hema(D), 간격 1.6m

| t(s) | 수 | 결과 |
|---|---|---|
| 0.45 | D 롱소드 베기(reach 1.80m) | G 방패 블록(param 0.35), 관통 0m |
| 0.85 | G 폼멜(step 0.6, reach 1.40m) | D 중간(param 0.5) 블록, 관통 0m |
| 1.30 | G 방패 밀기(step 0.7, reach 1.40m) | D 칼끝(param 0.95) 블록 실패, 접촉 경고, 관통 0.015m |
| 1.75 | D 찌르기(reach 1.80m) | G 방패 블록(param 0.35), 관통 0m |
| 2.30 | G 몸싸움(step 0.8, reach 1.40m) | D 중간 블록, 관통 0m |

## 매치 4 — krav-maga(K) vs kendo(A), 간격 1.9m

| t(s) | 수 | 결과 |
|---|---|---|
| 0.42 | A 머리 베기(fumikomi, reach 2.25m) | K 전완 디플렉트(param 0.45), 관통 0m |
| 0.77 | K 팔꿈치(진입 없음, reach 0.50m) | miss, 간격 1.9m에 닿지 않음 (timing FAIL) |
| 1.17 | A 손목 베기(reach 1.85m) | K 무장해제(param 0.35), outcome=disarmed, 관통 0m |
| 1.57 | K 무릎(step 1.3, reach 1.95m) | A 중간 블록, 관통 0m. 이후 K escape로 종료 |

## 읽는 법

- lint가 잡는 실패는 세 종류로 분리된다: 접촉 지점(칼끝 블록),
  타이밍(블록 지연 > 공격 시간), 관통(결과 깊이).
- 네 매치 모두 `unsupported=[]`로 전 문법이 파싱·실행됐다.
- 근접 박투 어휘는 `step=` 진입이 없으면 miss로 판정된다. 매치 4의
  팔꿈치가 그 실패를, 무릎(step 1.3)이 성공 조건을 보여준다.
