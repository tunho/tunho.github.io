---
date: 2026-12-08
title: "갑상선 영양제 의사결정 지원"
summary: "PubMed 문헌 검색 · 규칙 기반 판정 · 자연어 설명"
weight: 5
---

영양제에 관한 문헌을 찾는 일과 환자의 상태에 맞게 주의사항을 판정하는 일에는 서로 다른 정보가 필요합니다. 저는 FastAPI 상담 서비스에서 다음 세 단계를 연결했습니다.

1. **문헌 검색.** 검색이 활성화되면 PubMed에서 관련 논문을 찾고 제목, 초록, PMID를 근거 기록에 담습니다. 사용자가 설명의 출처를 확인할 수 있습니다.
2. **판정.** 안전성 엔진과 결정론적 규칙이 환자의 진단·복용약, 성분, 등록된 근거 수준을 바탕으로 결과를 정합니다. 중대한 경고가 있으면 금기 판정을 먼저 반환할 수 있습니다.
3. **설명.** 언어 모델이 결정된 범주와 근거가 담긴 구조화 결과를 받아 읽기 쉬운 문장으로 풀어냅니다. 결과에는 적용 규칙과 경고가 함께 남습니다.

[상담 흐름](https://github.com/tunho/thyroid-supplement-cdss/blob/main/app/services/thyroid/orchestrator.py) · [판정 엔진](https://github.com/tunho/thyroid-supplement-cdss/blob/main/domain/thyroid/decision.py) · [설명 생성](https://github.com/tunho/thyroid-supplement-cdss/blob/main/domain/thyroid/llm_response.py)
