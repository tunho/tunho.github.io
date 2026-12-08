---
date: 2026-12-08
title: "A web viewer for atypical femoral fracture detection"
summary: "DICOM viewer development and inference serving"
weight: 4
---

I built a web system for reviewing a lab-trained atypical femoral fracture (AFF) detector’s findings alongside the original X-ray.

I developed the Vue 3 and TypeScript DICOM viewer, including window/level controls and a ruler that uses pixel spacing to measure distances in millimeters. I integrated the lab’s models into a FastAPI service that classifies the image region and view, locates the femur, and detects suspected AFF lesions. I connected the results to the viewer as overlays and deployed the system on AWS EC2.

[DICOM viewer code](https://github.com/tunho/aff-diagnosis-system/blob/main/Diagnosis-System/src/components/ViewerCanvas.vue) · [Inference endpoint](https://github.com/tunho/aff-diagnosis-system/blob/main/backend/api/predict.py)
