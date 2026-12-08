---
date: 2026-12-08
title: "Learning When to Correct: Selective Calibration for Monocular Kinematics"
summary: "WACV 2027 본회의 채택 · 제1저자"
weight: 1
---

**Jun Ho Lee, Dongjun Kang, Kyungsu Lee** · WACV 2027 본회의 Application Track 채택

단일 카메라로 스쿼트를 촬영하면 프레임마다 무릎각 추정의 정확도가 다릅니다. 오차가 큰 프레임에는 보정이 도움이 되지만, 이미 정확한 각도에 같은 처리를 하면 오차가 커질 수 있습니다. 저는 이 문제를 다룬 논문의 제1저자입니다.

ExtraTrees 회귀 모델이 보정된 각도를 제안합니다. 두 번째 모델은 보정을 적용했을 때 절대오차가 얼마나 줄어들지 예측합니다. 예상 이득이 양수인 프레임에서 보정값을 쓰고, 나머지는 원래 추정값을 유지합니다. 추론에는 참조 각도가 필요하지 않습니다.

### 평가 결과

82명, 촬영 도메인 4개, 자세 추정기 4종에서 3,482,820개의 **추정기–프레임 조합**을 평가했습니다. 피험자 안에서 먼저 오차를 평균하고, 각 도메인·추정기 조합 안에서 피험자별 값을 평균한 뒤 16개 조합에 같은 가중치를 주었습니다.

| 무릎각 추정 방식 | Macro MAE | 원래 오차가 5° 이내였으나 보정 후 5°를 벗어난 비율 |
|---|---:|---:|
| 보정 전 | 12.54° | — |
| 모든 프레임에 ExtraTrees 보정 | 6.22° | 34.7% |
| 프레임별 선택적 보정 | **5.94°** | **16.5%** |

[학회 채택 목록](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers) · [MacsLAB 연구 소개](https://jbnu.macs.or.kr/en/post/26-10-15-wacv2027-accepted/)
