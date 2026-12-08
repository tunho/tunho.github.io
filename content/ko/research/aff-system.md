---
date: 2026-12-08
title: "비전형 대퇴골골절 진단 보조 웹 시스템"
summary: "DICOM 뷰어 개발 · 추론 파이프라인 통합 및 서빙"
weight: 4
---

대퇴골 X-ray에서 비전형 대퇴골골절(AFF) 의심 부위를 찾는 연구실 모델을 원본 영상과 함께 검토할 수 있도록 웹 시스템으로 연결했습니다.

저는 Vue 3와 TypeScript로 DICOM 뷰어를 개발했습니다. 사용자는 영상의 밝기와 대비(Window/Level)를 조절하고, 픽셀 간격 정보를 이용해 거리를 mm 단위로 잴 수 있습니다. FastAPI 서버에는 연구실이 학습한 모델을 연결해 촬영 부위·자세 분류, 대퇴골 검출, AFF 병변 검출 순으로 추론을 수행하도록 했습니다. 검출 결과를 뷰어 위에 표시하는 과정과 AWS EC2 배포까지 담당했습니다.

[DICOM 뷰어 코드](https://github.com/tunho/aff-diagnosis-system/blob/main/Diagnosis-System/src/components/ViewerCanvas.vue) · [추론 엔드포인트](https://github.com/tunho/aff-diagnosis-system/blob/main/backend/api/predict.py)
