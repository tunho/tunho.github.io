---
date: 2026-12-08
title: "단안 무릎각 추정의 잔차 보정"
summary: "MediaPipe 선행 연구 · 4개 데이터셋, 84명"
weight: 2
---

단일 RGB 카메라에서 얻은 MediaPipe 무릎각에는 반복되는 오차가 있습니다. 저는 참조 3D 무릎각에서 MediaPipe 추정값을 뺀 잔차를 ExtraTrees로 학습하고, 예측 잔차를 원래 각도에 더하는 방법을 평가했습니다.

84명의 데이터를 모은 통합 평가에서 **무릎각 평균 절대오차(MAE)가 13.74°에서 8.47°로 38.4% 줄었습니다**. 피험자를 분리한 평가와 데이터셋 하나를 통째로 제외한 전이 평가를 함께 수행했습니다. 학습 때 보지 못한 데이터셋에서는 같은 개선이 일관되게 나타나지 않았습니다.

[실험 코드와 결과표](https://github.com/tunho/squat-knee-residual-correction) · [재현 절차](https://github.com/tunho/squat-knee-residual-correction/blob/main/REPRODUCE.md)
