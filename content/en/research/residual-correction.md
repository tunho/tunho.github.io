---
date: 2026-12-08
title: "Residual correction for monocular knee angles"
summary: "Earlier MediaPipe study · 84 participants across four datasets"
weight: 2
---

I studied whether a regressor could learn the recurring error in MediaPipe knee angles from a single RGB camera. I trained ExtraTrees to predict the difference between the reference 3D angle and the MediaPipe estimate, then added the predicted residual to the original angle.

In the pooled evaluation of 84 participants across four datasets, **knee-angle mean absolute error (MAE) fell from 13.74° to 8.47°, a 38.4% reduction**. I also evaluated held-out participants and held-out datasets. Gains were less consistent when an entire dataset was unseen during training.

[Experimental code and results](https://github.com/tunho/squat-knee-residual-correction) · [Reproduction guide](https://github.com/tunho/squat-knee-residual-correction/blob/main/REPRODUCE.md)
