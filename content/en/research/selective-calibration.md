---
date: 2026-12-08
title: "Learning When to Correct: Selective Calibration for Monocular Kinematics"
summary: "First author · Accepted to the WACV 2027 Main Conference"
weight: 1
---

**Jun Ho Lee, Dongjun Kang, Kyungsu Lee** · Accepted to the WACV 2027 Main Conference, Application Track

A single camera can capture a squat, but the accuracy of the estimated knee angle varies from frame to frame. A correction that helps a poor estimate can also spoil an accurate one. I am the first author of this study on deciding when to keep the original angle.

An ExtraTrees regressor proposes a corrected angle. A second model predicts how much the correction will reduce absolute error. It accepts the candidate when the predicted gain is positive and otherwise keeps the original estimate. The system makes this choice without a reference angle at inference time.

### Evaluation

We evaluated 82 participants across four capture domains and four pose estimators, giving 3,482,820 **estimator–frame evaluations**. We averaged absolute error within each participant, then across participants in each domain–estimator combination, and weighted all 16 combinations equally.

| Estimate | Macro MAE | Share of initially accurate frames (within 5°) pushed outside tolerance |
|---|---:|---:|
| Original knee angle | 12.54° | — |
| ExtraTrees correction on every frame | 6.22° | 34.7% |
| Selective correction | **5.94°** | **16.5%** |

[Conference acceptance list](https://wacv.thecvf.com/Conferences/2027/AcceptedPapers) · [MacsLAB research announcement](https://jbnu.macs.or.kr/en/post/26-10-15-wacv2027-accepted/)
