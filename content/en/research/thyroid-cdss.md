---
date: 2026-12-08
title: "Decision support for supplement use in thyroid care"
summary: "PubMed retrieval, rule-based decisions, and natural-language explanations"
weight: 5
---

Finding a relevant paper and deciding which safety rule applies to a patient are different tasks. I connected three components in a FastAPI consultation service for supplement use in thyroid care.

1. **Retrieval.** When literature retrieval is enabled, the service searches PubMed and collects titles, abstracts, and PMIDs so users can trace the evidence.
2. **Decision.** Deterministic rules use the patient’s conditions and medications, the ingredient, and the evidence level recorded in the rule table to assign a decision category. A critical warning can trigger an immediate contraindication decision.
3. **Explanation.** A language model receives the structured result and turns it into a readable explanation. The result retains the applied rules and safety warnings.

[Consultation pipeline](https://github.com/tunho/thyroid-supplement-cdss/blob/main/app/services/thyroid/orchestrator.py) · [Decision engine](https://github.com/tunho/thyroid-supplement-cdss/blob/main/domain/thyroid/decision.py) · [Explanation generator](https://github.com/tunho/thyroid-supplement-cdss/blob/main/domain/thyroid/llm_response.py)
