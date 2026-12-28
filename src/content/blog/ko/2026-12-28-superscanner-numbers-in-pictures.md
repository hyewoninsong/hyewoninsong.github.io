---
title: "스캐너의 문턱이 사진에서 무엇을 보는지 그림 84장으로 그렸다 — 숫자 112개 중 80개는 고른 기록이 없었다"
date: 2026-12-28T08:30:34+09:00
app: "superscanner"
tags: ["devlog", "data"]
summary: "악보를 찍으면 펴 주는 스캐너의 문턱과 배율이 실제 사진에서 무엇을 찾고 어떤 값이 나오는지, 쇼팽 여섯 쪽의 단계마다 사진 위에 그렸다. 그리는 김에 숫자 112개의 출처를 따져 보니 80개는 왜 그 값인지 남은 기록이 없었다."
---

보정 코드에는 0.39, 0.45, 14 같은 숫자가 백 개 넘게 박혀 있다. 그 숫자들이 다른 악보에서도 통할지 판단하려면, 각 숫자가 사진에서 무엇을 보는지부터 눈으로 봐야 했다. 그래서 쇼팽 연습곡 여섯 쪽이 보정 단계를 지날 때마다, 그 단계가 찾은 것을 사진 위에 표시하고 숫자와 판정을 그림 안에 적었다.

[앞 글](/ko/blog/2026-12-27-superscanner-stage-trace/)에서는 이 여섯 장이 문턱을 맞출 때 쓴 사진이라 과적합을 가려내지 못한다는 것까지 봤다. 이번에는 숫자 하나하나를 들여다본다.

## 배율의 기준은 전부 그 사진에서 잰다

"0.45칸보다 두꺼우면 오선이 아니다" 같은 규칙에서 칸은 고정된 픽셀이 아니다. 사진마다 잰다.

쪽을 세로로 200군데쯤 훑으면서 검은 구간 하나와 그 아래 흰 구간 하나를 한 쌍으로 묶고, 쌍의 높이를 센다. 가장 많이 나온 높이가 오선 칸이다. 오선은 같은 간격이 쪽 전체에 수천 번 되풀이되니까 음표나 글자보다 표가 훨씬 많다. 이 쪽에서는 14px에 9,511표가 몰렸다.

[![92쪽. 오선 칸 재기: 확대한 오선 위의 쌍 높이와, 14px에 봉우리가 선 표](/blog/superscanner-numbers-in-pictures/p92-03-staff-space.jpg)](/blog/superscanner-numbers-in-pictures/p92-03-staff-space.jpg)

같은 쌍에서 검은 구간의 평균이 선 굵기다. 선 굵기를 칸으로 나눈 값이 0.39를 넘으면 오선이 아니라 글줄로 본다. 이 책은 0.17–0.19가 나왔다.

"다섯 줄"은 생각과 달랐다. 코드는 줄을 다섯 개씩 묶지 않는다. 줄 하나마다 네 칸 안쪽에 정수 칸 간격의 이웃이 3–5개 있는지를 본다. 그래서 아래 그림의 빨간 줄, 곧 이음줄과 옥타브 표시와 빔은 길어도 탈락한다. 이웃이 없기 때문이다.

[![92쪽. 오선으로 인정한 초록 줄과 탈락한 빨간 줄](/blog/superscanner-numbers-in-pictures/p92-05-chains.jpg)](/blog/superscanner-numbers-in-pictures/p92-05-chains.jpg)

## 92쪽이 지나간 열네 단계

종이를 찾는다. 아이폰에서는 Vision이 잡은 초록 네모를 쓴다. 코어의 자체 검출(주황)은 옆쪽 종이까지 한 덩어리로 잡아서 삼각형에 가까운 모양이 됐다.

[![92쪽. 종이 찾기와 원근 펴기: Vision이 잡은 초록 네모와 코어가 잡은 주황 네모, 편 결과](/blog/superscanner-numbers-in-pictures/p92-01-page-finding.jpg)](/blog/superscanner-numbers-in-pictures/p92-01-page-finding.jpg)

종이보다 30% 넘게 어두운 픽셀을 잉크로 본다. 종이 밝기는 작은 네모마다 따로 읽어서 그림자가 져도 기준이 따라간다.

[![92쪽. 잉크 가려내기: 회색 그림과 잉크로 판정된 픽셀](/blog/superscanner-numbers-in-pictures/p92-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p92-02-ink.jpg)

쪽을 한 칸 너비의 세로 띠로 자르고, 띠마다 가로로 긴 가는 조각이 있는 높이를 찍는다. 초록은 또렷한 줄, 파랑은 희미하지만 정수 칸 자리에 이웃이 셋 있어서 인정된 줄이다.

[![92쪽. 세로 띠마다 줄이 지나는 높이를 찍은 점](/blog/superscanner-numbers-in-pictures/p92-04-strip-peaks.jpg)](/blog/superscanner-numbers-in-pictures/p92-04-strip-peaks.jpg)

줄마다 가장 높은 곳과 낮은 곳의 차이를 칸으로 나눈 것이 휨이다. 보통 줄이 1.51칸, 가장 휜 줄이 3.14칸이었다.

[![92쪽. 줄마다 휨을 색으로 칠한 쪽과 두 줄의 높이 변화](/blog/superscanner-numbers-in-pictures/p92-06-wander.jpg)](/blog/superscanner-numbers-in-pictures/p92-06-wander.jpg)

수평을 맞춘 뒤 같은 그림을 다시 따라가서 잰다. 5%와 0.02칸 넘게 나아지고, 보던 줄의 90%가 여전히 보여야 남긴다. 1.51칸이 0.20칸이 됐다.

[![92쪽. 수평 맞추기 전후의 같은 띠와 채택 판정 표](/blog/superscanner-numbers-in-pictures/p92-07-level.jpg)](/blog/superscanner-numbers-in-pictures/p92-07-level.jpg)

세로 획은 키가 3칸을 넘고 가늘고 곧은 덩어리다. 기둥과 세로줄이 여기에 든다. 주황 네모는 후보였다가 탈락한 것들이다.

[![92쪽. 인정한 세로 획과 기울기, 탈락한 덩어리](/blog/superscanner-numbers-in-pictures/p92-08-strokes.jpg)](/blog/superscanner-numbers-in-pictures/p92-08-strokes.jpg)

[![92쪽. 세우기 전후의 같은 기둥과 채택 판정 표](/blog/superscanner-numbers-in-pictures/p92-09-upright.jpg)](/blog/superscanner-numbers-in-pictures/p92-09-upright.jpg)

수평 맞추기와 세우기를 두 번까지 돌린다. 막대는 전과 후, 주황 줄은 넘어야 하는 문턱이다.

[![92쪽. 1, 2회차 판정을 전, 후, 문턱 막대로 그린 그림](/blog/superscanner-numbers-in-pictures/p92-10-decisions.jpg)](/blog/superscanner-numbers-in-pictures/p92-10-decisions.jpg)

채택된 단계들이 보정 지도 하나로 합쳐지고, 그 지도대로 결과를 다시 그린다.

[![92쪽. 원근만 편 그림 위의 보정 지도와 편 결과](/blog/superscanner-numbers-in-pictures/p92-11-warp-map.jpg)](/blog/superscanner-numbers-in-pictures/p92-11-warp-map.jpg)

필터는 편 결과에서 돈다. 종이 밝기로 나눠 그림자를 없애고, 흑백은 인쇄 진하기에 맞춘 두 문턱으로 자른다.

[![92쪽. 편 결과, 종이 밝기 지도, 밝기를 고른 결과](/blog/superscanner-numbers-in-pictures/p92-12-paper.jpg)](/blog/superscanner-numbers-in-pictures/p92-12-paper.jpg)

[![92쪽. 흑백의 밝기 분포와 두 문턱, 지운 티끌 위치](/blog/superscanner-numbers-in-pictures/p92-13-black-white.jpg)](/blog/superscanner-numbers-in-pictures/p92-13-black-white.jpg)

[![92쪽. 깨끗 스위치가 남긴 획과 지운 연한 것](/blog/superscanner-numbers-in-pictures/p92-14-clean.jpg)](/blog/superscanner-numbers-in-pictures/p92-14-clean.jpg)

## 그리고 나서야 보인 것

- **높은음자리표가 세로 획으로 잡혔다.** 기울기 +0.115로, 인쇄된 기둥에서는 나올 수 없는 값이다. 뒤에 이웃과 다른 획을 버리는 단계가 있지만, 둘레에 획이 넷이 안 되면 견주지 않는다. 이 획은 이웃이 모자라서 걸러지지 않고 펴는 데 쓰였다. 처음에는 그 단계가 걸러 준다고 적었는데, 재 보니 획 셋 가운데 둘이 이웃이 모자라 검사 없이 지나갔다. 이웃이 모자라면 쪽 전체와 견주도록 코어를 고쳤다.
- **오선 후보 중 쪽마다 10–24개가 탈락한다.** 걸러 내는 일은 선 굵기 문턱이 아니라 이웃 수 규칙이 한다. 실제 글줄의 굵기 비율은 0.28–0.30이라 0.39 문턱을 그냥 통과한다.
- **여섯 장이 시험하지 못한 문턱이 많다.** 칸은 여섯 장 모두 14px이라 그림을 키우는 단계가 한 번도 안 돌았고, 인쇄 진하기도 모두 1.00이라 연한 인쇄용 문턱 이동도 안 움직였다.

## 112개 중 80개는 왜 그 값인지 기록이 없다

숫자마다 커밋, 결정 문서, 시험 기록을 뒤져 값을 어떻게 골랐는지 찾았다.

| 근거 | 개수 |
|---|---|
| 악보나 물리 규칙에서 나옴 (다섯 줄, 네 칸, 기둥 약 3.5칸) | 10 |
| 사진으로 시험한 기록이 있음 | 7 |
| 어떤 사진에서 틀려서 바꾼 기록이 있음 | 9 |
| 지어낸 그림으로만 맞춤 | 3 |
| 표준 기법 | 3 |
| 기록 없음 | 80 |

기록 없는 80개의 대부분은 첫 구현 때 시험용 스크립트의 값을 그대로 옮긴 것이다. 틀렸다는 뜻은 아니다. 과적합인지 아닌지조차 지금은 알 수 없다는 뜻이다. 기록이 있는 값도 근거 사진은 거의 이 책 한 권이다.

악보 규칙에서 나온 값은 5선보에서는 책이 바뀌어도 통한다. 대신 6줄 타브나 타악기 한 줄 악보에서는 규칙 자체가 안 맞는다.

## 여섯 쪽의 숫자를 한 표에

쪽마다 그림 14장이 단계 순서대로 있고, 그림을 누르면 크게 열린다. 그림 아래 표에는 각 숫자가 무엇을 찾는지, 그 쪽에서 나온 값, 판정을 적었다. 표시는 코어의 복사본에 그림을 내보내는 코드만 넣어 뽑았고 판단 로직은 건드리지 않았다. 쪽마다의 값을 모으면 이렇다.

| 쪽 | 오선 칸 | 선 굵기 ÷ 칸 (문턱 0.39) | 오선 줄 수 (5 이상) | 덮은 길이 (2.5 이상) | 보통 줄의 휨 (칸), 처음 → 끝 |
|---|---|---|---|---|---|
| 92쪽 | 14px | 0.167 | 55 | 43.7 | 1.51 → 0.09 |
| 91쪽 | 14px | 0.182 | 57 | 43.4 | 1.11 → 0.07 |
| 90쪽 | 14px | 0.190 | 58 | 45.4 | 1.38 → 0.08 |
| 89쪽 | 14px | 0.180 | 59 | 50.3 | 2.80 → 0.10 |
| 88쪽 | 14px | 0.181 | 71 | 56.2 | 1.07 → 0.10 |
| 87쪽 | 14px | 0.166 | 54 | 43.6 | 1.46 → 0.07 |

| 쪽 | 세로 획 (30 이상) | 평균 기울기 | 인쇄 진하기 | 지운 티끌 | 채택 판정 |
|---|---|---|---|---|---|
| 92쪽 | 134 | 0.0149 | 1.00 | 65 | 1회차 수평 채택, 1회차 세우기 채택, 2회차 수평 채택, 2회차 세우기 채택 |
| 91쪽 | 99 | 0.0172 | 1.00 | 16 | 1회차 수평 채택, 1회차 세우기 채택, 2회차 수평 채택, 2회차 세우기 채택 |
| 90쪽 | 143 | 0.0206 | 1.00 | 35 | 1회차 수평 채택, 1회차 세우기 채택, 2회차 수평 채택, 2회차 세우기 채택 |
| 89쪽 | 179 | 0.0208 | 1.00 | 30 | 1회차 수평 채택, 1회차 세우기 채택, 2회차 수평 채택, 2회차 세우기 채택 |
| 88쪽 | 160 | 0.0159 | 1.00 | 46 | 1회차 수평 채택, 1회차 세우기 채택, 2회차 수평 채택, **2회차 세우기 버림** |
| 87쪽 | 117 | 0.0182 | 1.00 | 19 | 1회차 수평 채택, 1회차 세우기 채택, 2회차 수평 채택, 2회차 세우기 채택 |

"지운 티끌"의 절반쯤은 먼지가 아니라 8va 점선의 점이었다. 그림을 그린 뒤에 알았고, 흑백 필터는 이제 속이 검은 덩어리를 남긴다: [먼지라고 지운 것의 절반은 점선이었다](/ko/blog/2026-12-28-superscanner-bw-specks/). 아래 13번 그림들은 고치기 전의 것이다.

여섯 장 모두 같은 책, 같은 조명이다. 한 칸 14px과 인쇄 진하기 1.00이 여섯 장 모두 같아서, 이 사진들로는 그 두 숫자의 문턱을 시험하지 못한다.

## 나머지 다섯 쪽

같은 열네 단계를 나머지 쪽에도 그렸다. 88쪽은 2회차 세우기가 버려진 유일한 쪽이다.

### 91쪽

[![91쪽. 종이 찾기와 원근 펴기: Vision이 잡은 초록 네모와 코어가 잡은 주황 네모, 편 결과](/blog/superscanner-numbers-in-pictures/p91-01-page-finding.jpg)](/blog/superscanner-numbers-in-pictures/p91-01-page-finding.jpg)

[![91쪽. 잉크 가려내기: 회색 그림과 잉크로 판정된 픽셀](/blog/superscanner-numbers-in-pictures/p91-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p91-02-ink.jpg)

[![91쪽. 오선 칸 재기: 확대한 오선 위의 쌍 높이와, 14px에 봉우리가 선 표](/blog/superscanner-numbers-in-pictures/p91-03-staff-space.jpg)](/blog/superscanner-numbers-in-pictures/p91-03-staff-space.jpg)

[![91쪽. 세로 띠마다 줄이 지나는 높이를 찍은 점](/blog/superscanner-numbers-in-pictures/p91-04-strip-peaks.jpg)](/blog/superscanner-numbers-in-pictures/p91-04-strip-peaks.jpg)

[![91쪽. 오선으로 인정한 초록 줄과 탈락한 빨간 줄](/blog/superscanner-numbers-in-pictures/p91-05-chains.jpg)](/blog/superscanner-numbers-in-pictures/p91-05-chains.jpg)

[![91쪽. 줄마다 휨을 색으로 칠한 쪽과 두 줄의 높이 변화](/blog/superscanner-numbers-in-pictures/p91-06-wander.jpg)](/blog/superscanner-numbers-in-pictures/p91-06-wander.jpg)

[![91쪽. 수평 맞추기 전후의 같은 띠와 채택 판정 표](/blog/superscanner-numbers-in-pictures/p91-07-level.jpg)](/blog/superscanner-numbers-in-pictures/p91-07-level.jpg)

[![91쪽. 인정한 세로 획과 기울기, 탈락한 덩어리](/blog/superscanner-numbers-in-pictures/p91-08-strokes.jpg)](/blog/superscanner-numbers-in-pictures/p91-08-strokes.jpg)

[![91쪽. 세우기 전후의 같은 기둥과 채택 판정 표](/blog/superscanner-numbers-in-pictures/p91-09-upright.jpg)](/blog/superscanner-numbers-in-pictures/p91-09-upright.jpg)

[![91쪽. 1, 2회차 판정을 전, 후, 문턱 막대로 그린 그림](/blog/superscanner-numbers-in-pictures/p91-10-decisions.jpg)](/blog/superscanner-numbers-in-pictures/p91-10-decisions.jpg)

[![91쪽. 원근만 편 그림 위의 보정 지도와 편 결과](/blog/superscanner-numbers-in-pictures/p91-11-warp-map.jpg)](/blog/superscanner-numbers-in-pictures/p91-11-warp-map.jpg)

[![91쪽. 편 결과, 종이 밝기 지도, 밝기를 고른 결과](/blog/superscanner-numbers-in-pictures/p91-12-paper.jpg)](/blog/superscanner-numbers-in-pictures/p91-12-paper.jpg)

[![91쪽. 흑백의 밝기 분포와 두 문턱, 지운 티끌 위치](/blog/superscanner-numbers-in-pictures/p91-13-black-white.jpg)](/blog/superscanner-numbers-in-pictures/p91-13-black-white.jpg)

[![91쪽. 깨끗 스위치가 남긴 획과 지운 연한 것](/blog/superscanner-numbers-in-pictures/p91-14-clean.jpg)](/blog/superscanner-numbers-in-pictures/p91-14-clean.jpg)

### 90쪽

[![90쪽. 종이 찾기와 원근 펴기: Vision이 잡은 초록 네모와 코어가 잡은 주황 네모, 편 결과](/blog/superscanner-numbers-in-pictures/p90-01-page-finding.jpg)](/blog/superscanner-numbers-in-pictures/p90-01-page-finding.jpg)

[![90쪽. 잉크 가려내기: 회색 그림과 잉크로 판정된 픽셀](/blog/superscanner-numbers-in-pictures/p90-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p90-02-ink.jpg)

[![90쪽. 오선 칸 재기: 확대한 오선 위의 쌍 높이와, 14px에 봉우리가 선 표](/blog/superscanner-numbers-in-pictures/p90-03-staff-space.jpg)](/blog/superscanner-numbers-in-pictures/p90-03-staff-space.jpg)

[![90쪽. 세로 띠마다 줄이 지나는 높이를 찍은 점](/blog/superscanner-numbers-in-pictures/p90-04-strip-peaks.jpg)](/blog/superscanner-numbers-in-pictures/p90-04-strip-peaks.jpg)

[![90쪽. 오선으로 인정한 초록 줄과 탈락한 빨간 줄](/blog/superscanner-numbers-in-pictures/p90-05-chains.jpg)](/blog/superscanner-numbers-in-pictures/p90-05-chains.jpg)

[![90쪽. 줄마다 휨을 색으로 칠한 쪽과 두 줄의 높이 변화](/blog/superscanner-numbers-in-pictures/p90-06-wander.jpg)](/blog/superscanner-numbers-in-pictures/p90-06-wander.jpg)

[![90쪽. 수평 맞추기 전후의 같은 띠와 채택 판정 표](/blog/superscanner-numbers-in-pictures/p90-07-level.jpg)](/blog/superscanner-numbers-in-pictures/p90-07-level.jpg)

[![90쪽. 인정한 세로 획과 기울기, 탈락한 덩어리](/blog/superscanner-numbers-in-pictures/p90-08-strokes.jpg)](/blog/superscanner-numbers-in-pictures/p90-08-strokes.jpg)

[![90쪽. 세우기 전후의 같은 기둥과 채택 판정 표](/blog/superscanner-numbers-in-pictures/p90-09-upright.jpg)](/blog/superscanner-numbers-in-pictures/p90-09-upright.jpg)

[![90쪽. 1, 2회차 판정을 전, 후, 문턱 막대로 그린 그림](/blog/superscanner-numbers-in-pictures/p90-10-decisions.jpg)](/blog/superscanner-numbers-in-pictures/p90-10-decisions.jpg)

[![90쪽. 원근만 편 그림 위의 보정 지도와 편 결과](/blog/superscanner-numbers-in-pictures/p90-11-warp-map.jpg)](/blog/superscanner-numbers-in-pictures/p90-11-warp-map.jpg)

[![90쪽. 편 결과, 종이 밝기 지도, 밝기를 고른 결과](/blog/superscanner-numbers-in-pictures/p90-12-paper.jpg)](/blog/superscanner-numbers-in-pictures/p90-12-paper.jpg)

[![90쪽. 흑백의 밝기 분포와 두 문턱, 지운 티끌 위치](/blog/superscanner-numbers-in-pictures/p90-13-black-white.jpg)](/blog/superscanner-numbers-in-pictures/p90-13-black-white.jpg)

[![90쪽. 깨끗 스위치가 남긴 획과 지운 연한 것](/blog/superscanner-numbers-in-pictures/p90-14-clean.jpg)](/blog/superscanner-numbers-in-pictures/p90-14-clean.jpg)

### 89쪽

[![89쪽. 종이 찾기와 원근 펴기: Vision이 잡은 초록 네모와 코어가 잡은 주황 네모, 편 결과](/blog/superscanner-numbers-in-pictures/p89-01-page-finding.jpg)](/blog/superscanner-numbers-in-pictures/p89-01-page-finding.jpg)

[![89쪽. 잉크 가려내기: 회색 그림과 잉크로 판정된 픽셀](/blog/superscanner-numbers-in-pictures/p89-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p89-02-ink.jpg)

[![89쪽. 오선 칸 재기: 확대한 오선 위의 쌍 높이와, 14px에 봉우리가 선 표](/blog/superscanner-numbers-in-pictures/p89-03-staff-space.jpg)](/blog/superscanner-numbers-in-pictures/p89-03-staff-space.jpg)

[![89쪽. 세로 띠마다 줄이 지나는 높이를 찍은 점](/blog/superscanner-numbers-in-pictures/p89-04-strip-peaks.jpg)](/blog/superscanner-numbers-in-pictures/p89-04-strip-peaks.jpg)

[![89쪽. 오선으로 인정한 초록 줄과 탈락한 빨간 줄](/blog/superscanner-numbers-in-pictures/p89-05-chains.jpg)](/blog/superscanner-numbers-in-pictures/p89-05-chains.jpg)

[![89쪽. 줄마다 휨을 색으로 칠한 쪽과 두 줄의 높이 변화](/blog/superscanner-numbers-in-pictures/p89-06-wander.jpg)](/blog/superscanner-numbers-in-pictures/p89-06-wander.jpg)

[![89쪽. 수평 맞추기 전후의 같은 띠와 채택 판정 표](/blog/superscanner-numbers-in-pictures/p89-07-level.jpg)](/blog/superscanner-numbers-in-pictures/p89-07-level.jpg)

[![89쪽. 인정한 세로 획과 기울기, 탈락한 덩어리](/blog/superscanner-numbers-in-pictures/p89-08-strokes.jpg)](/blog/superscanner-numbers-in-pictures/p89-08-strokes.jpg)

[![89쪽. 세우기 전후의 같은 기둥과 채택 판정 표](/blog/superscanner-numbers-in-pictures/p89-09-upright.jpg)](/blog/superscanner-numbers-in-pictures/p89-09-upright.jpg)

[![89쪽. 1, 2회차 판정을 전, 후, 문턱 막대로 그린 그림](/blog/superscanner-numbers-in-pictures/p89-10-decisions.jpg)](/blog/superscanner-numbers-in-pictures/p89-10-decisions.jpg)

[![89쪽. 원근만 편 그림 위의 보정 지도와 편 결과](/blog/superscanner-numbers-in-pictures/p89-11-warp-map.jpg)](/blog/superscanner-numbers-in-pictures/p89-11-warp-map.jpg)

[![89쪽. 편 결과, 종이 밝기 지도, 밝기를 고른 결과](/blog/superscanner-numbers-in-pictures/p89-12-paper.jpg)](/blog/superscanner-numbers-in-pictures/p89-12-paper.jpg)

[![89쪽. 흑백의 밝기 분포와 두 문턱, 지운 티끌 위치](/blog/superscanner-numbers-in-pictures/p89-13-black-white.jpg)](/blog/superscanner-numbers-in-pictures/p89-13-black-white.jpg)

[![89쪽. 깨끗 스위치가 남긴 획과 지운 연한 것](/blog/superscanner-numbers-in-pictures/p89-14-clean.jpg)](/blog/superscanner-numbers-in-pictures/p89-14-clean.jpg)

### 88쪽

[![88쪽. 종이 찾기와 원근 펴기: Vision이 잡은 초록 네모와 코어가 잡은 주황 네모, 편 결과](/blog/superscanner-numbers-in-pictures/p88-01-page-finding.jpg)](/blog/superscanner-numbers-in-pictures/p88-01-page-finding.jpg)

[![88쪽. 잉크 가려내기: 회색 그림과 잉크로 판정된 픽셀](/blog/superscanner-numbers-in-pictures/p88-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p88-02-ink.jpg)

[![88쪽. 오선 칸 재기: 확대한 오선 위의 쌍 높이와, 14px에 봉우리가 선 표](/blog/superscanner-numbers-in-pictures/p88-03-staff-space.jpg)](/blog/superscanner-numbers-in-pictures/p88-03-staff-space.jpg)

[![88쪽. 세로 띠마다 줄이 지나는 높이를 찍은 점](/blog/superscanner-numbers-in-pictures/p88-04-strip-peaks.jpg)](/blog/superscanner-numbers-in-pictures/p88-04-strip-peaks.jpg)

[![88쪽. 오선으로 인정한 초록 줄과 탈락한 빨간 줄](/blog/superscanner-numbers-in-pictures/p88-05-chains.jpg)](/blog/superscanner-numbers-in-pictures/p88-05-chains.jpg)

[![88쪽. 줄마다 휨을 색으로 칠한 쪽과 두 줄의 높이 변화](/blog/superscanner-numbers-in-pictures/p88-06-wander.jpg)](/blog/superscanner-numbers-in-pictures/p88-06-wander.jpg)

[![88쪽. 수평 맞추기 전후의 같은 띠와 채택 판정 표](/blog/superscanner-numbers-in-pictures/p88-07-level.jpg)](/blog/superscanner-numbers-in-pictures/p88-07-level.jpg)

[![88쪽. 인정한 세로 획과 기울기, 탈락한 덩어리](/blog/superscanner-numbers-in-pictures/p88-08-strokes.jpg)](/blog/superscanner-numbers-in-pictures/p88-08-strokes.jpg)

[![88쪽. 세우기 전후의 같은 기둥과 채택 판정 표](/blog/superscanner-numbers-in-pictures/p88-09-upright.jpg)](/blog/superscanner-numbers-in-pictures/p88-09-upright.jpg)

[![88쪽. 1, 2회차 판정을 전, 후, 문턱 막대로 그린 그림](/blog/superscanner-numbers-in-pictures/p88-10-decisions.jpg)](/blog/superscanner-numbers-in-pictures/p88-10-decisions.jpg)

[![88쪽. 원근만 편 그림 위의 보정 지도와 편 결과](/blog/superscanner-numbers-in-pictures/p88-11-warp-map.jpg)](/blog/superscanner-numbers-in-pictures/p88-11-warp-map.jpg)

[![88쪽. 편 결과, 종이 밝기 지도, 밝기를 고른 결과](/blog/superscanner-numbers-in-pictures/p88-12-paper.jpg)](/blog/superscanner-numbers-in-pictures/p88-12-paper.jpg)

[![88쪽. 흑백의 밝기 분포와 두 문턱, 지운 티끌 위치](/blog/superscanner-numbers-in-pictures/p88-13-black-white.jpg)](/blog/superscanner-numbers-in-pictures/p88-13-black-white.jpg)

[![88쪽. 깨끗 스위치가 남긴 획과 지운 연한 것](/blog/superscanner-numbers-in-pictures/p88-14-clean.jpg)](/blog/superscanner-numbers-in-pictures/p88-14-clean.jpg)

### 87쪽

[![87쪽. 종이 찾기와 원근 펴기: Vision이 잡은 초록 네모와 코어가 잡은 주황 네모, 편 결과](/blog/superscanner-numbers-in-pictures/p87-01-page-finding.jpg)](/blog/superscanner-numbers-in-pictures/p87-01-page-finding.jpg)

[![87쪽. 잉크 가려내기: 회색 그림과 잉크로 판정된 픽셀](/blog/superscanner-numbers-in-pictures/p87-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p87-02-ink.jpg)

[![87쪽. 오선 칸 재기: 확대한 오선 위의 쌍 높이와, 14px에 봉우리가 선 표](/blog/superscanner-numbers-in-pictures/p87-03-staff-space.jpg)](/blog/superscanner-numbers-in-pictures/p87-03-staff-space.jpg)

[![87쪽. 세로 띠마다 줄이 지나는 높이를 찍은 점](/blog/superscanner-numbers-in-pictures/p87-04-strip-peaks.jpg)](/blog/superscanner-numbers-in-pictures/p87-04-strip-peaks.jpg)

[![87쪽. 오선으로 인정한 초록 줄과 탈락한 빨간 줄](/blog/superscanner-numbers-in-pictures/p87-05-chains.jpg)](/blog/superscanner-numbers-in-pictures/p87-05-chains.jpg)

[![87쪽. 줄마다 휨을 색으로 칠한 쪽과 두 줄의 높이 변화](/blog/superscanner-numbers-in-pictures/p87-06-wander.jpg)](/blog/superscanner-numbers-in-pictures/p87-06-wander.jpg)

[![87쪽. 수평 맞추기 전후의 같은 띠와 채택 판정 표](/blog/superscanner-numbers-in-pictures/p87-07-level.jpg)](/blog/superscanner-numbers-in-pictures/p87-07-level.jpg)

[![87쪽. 인정한 세로 획과 기울기, 탈락한 덩어리](/blog/superscanner-numbers-in-pictures/p87-08-strokes.jpg)](/blog/superscanner-numbers-in-pictures/p87-08-strokes.jpg)

[![87쪽. 세우기 전후의 같은 기둥과 채택 판정 표](/blog/superscanner-numbers-in-pictures/p87-09-upright.jpg)](/blog/superscanner-numbers-in-pictures/p87-09-upright.jpg)

[![87쪽. 1, 2회차 판정을 전, 후, 문턱 막대로 그린 그림](/blog/superscanner-numbers-in-pictures/p87-10-decisions.jpg)](/blog/superscanner-numbers-in-pictures/p87-10-decisions.jpg)

[![87쪽. 원근만 편 그림 위의 보정 지도와 편 결과](/blog/superscanner-numbers-in-pictures/p87-11-warp-map.jpg)](/blog/superscanner-numbers-in-pictures/p87-11-warp-map.jpg)

[![87쪽. 편 결과, 종이 밝기 지도, 밝기를 고른 결과](/blog/superscanner-numbers-in-pictures/p87-12-paper.jpg)](/blog/superscanner-numbers-in-pictures/p87-12-paper.jpg)

[![87쪽. 흑백의 밝기 분포와 두 문턱, 지운 티끌 위치](/blog/superscanner-numbers-in-pictures/p87-13-black-white.jpg)](/blog/superscanner-numbers-in-pictures/p87-13-black-white.jpg)

[![87쪽. 깨끗 스위치가 남긴 획과 지운 연한 것](/blog/superscanner-numbers-in-pictures/p87-14-clean.jpg)](/blog/superscanner-numbers-in-pictures/p87-14-clean.jpg)

## 지금 상태

코드는 아직 아무것도 바꾸지 않았다. 다음은 한 악보를 크기, 흐림, 선 굵기를 바꿔 가며 돌려서 판정이 뒤집히는 지점을 재는 일이다. 기록 없는 80개가 어디서 깨지는지는 그 표가 나와야 알 수 있다.
