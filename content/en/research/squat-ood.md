---
date: 2026-12-08
title: "Classifying familiar squats and detecting unfamiliar movements"
summary: "Accepted to KIISE KCC 2026 · First author and designated poster presenter"
weight: 3
---

**Junho Lee, Dongjun Kang, Kyungsu Lee** · Accepted to KIISE KCC 2026. I was the first author and designated poster presenter.

Does a model that classifies familiar squats accurately also recognize unfamiliar movements? I evaluated those abilities separately using pose sequences from a single RGB camera. We compared a 1D CNN with MC-Dropout (BCNN1D) against four deterministic models, using 712 in-distribution sequences and 298 out-of-distribution sequences.

**ConvNeXt1D** had the highest classification accuracy on familiar movements **(90.1%)**. **BCNN1D** had the highest AUROC for detecting unfamiliar movements, reaching 74.77% with entropy and 75.13% with energy scores.

[Poster PDF, in Korean](/ood-poster-kiise2026.pdf) · [Benchmark code](https://github.com/tunho/kiise_paper_2026/tree/main/experiments)
