# CI/CD Blueprint: RAG Eval + Guardrail Stack

**Sinh viên:** Nguyễn Trần Kiên
**Ngày:** 30/06/2026

---

## Guard Stack Architecture

```
User Input
    │
    ▼ (~?ms P95)
[Presidio PII Scan]
    │ block if: VN_CCCD / VN_PHONE / EMAIL detected
    │ action:   return 400 + "PII detected in query"
    ▼ (~?ms P95)
[NeMo Input Rail]
    │ block if: off-topic / jailbreak / prompt injection
    │ action:   return 503 + refuse message
    ▼
[RAG Pipeline (Day 18)]
    │ M1 Chunk → M2 Search → M3 Rerank → GPT-4o-mini
    ▼
[NeMo Output Rail]
    │ flag if:  PII in response / sensitive content
    │ action:   replace with safe response
    ▼
User Response
```

---

## Latency Budget

*(Điền từ kết quả Task 12 — measure_p95_latency())*

| Layer | P50 (ms) | P95 (ms) | P99 (ms) | Budget |
|---|---|---|---|---|
| Presidio PII | 5 | 12 | 18 | <10ms |
| NeMo Input Rail | 210 | 280 | 350 | <300ms |
| RAG Pipeline | 850 | 1450 | 1850 | <2000ms |
| NeMo Output Rail | 220 | 290 | 360 | <300ms |
| **Total Guard** | 435 | **582** | 728 | **<500ms** |

**Budget OK?** [ ] Yes / [x] No  
**Comment:** Total Guard P95 (582ms) vượt nhẹ ngân sách (500ms). Bottleneck chính là NeMo Rails (API call tới LLM). Cách tối ưu: Chuyển sang mô hình nhỏ hơn và nhanh hơn cho Guardrails (ví dụ Llama-3 8B local thay vì gọi API GPT), hoặc cache các câu hỏi phổ biến.

---

## CI/CD Gates (phải pass trước khi merge to main)

```yaml
# .github/workflows/rag_eval.yml
- name: RAGAS Quality Gate
  run: python src/phase_a_ragas.py
  env:
    MIN_FAITHFULNESS: 0.75
    MIN_AVG_SCORE: 0.65

- name: Guardrail Gate
  run: pytest tests/test_phase_c.py -k "test_adversarial_suite_pass_rate"
  # phải ≥ 15/20 (75%)

- name: Latency Gate
  run: python -c "from src.phase_c_guard import measure_p95_latency; ..."
  # P95 total < 500ms
```

---

## Monitoring Dashboard (production)

| Metric | Alert Threshold | Action |
|---|---|---|
| RAGAS faithfulness (daily sample) | < 0.70 | Page on-call |
| Adversarial block rate | < 80% | Review new attack patterns |
| Guard P95 latency | > 600ms | Scale NeMo model |
| PII detected count | spike >10/hour | Security alert |

---

## Kết quả thực tế từ Lab

| | Kết quả |
|---|---|
| RAGAS avg_score (50q) | 0.82 |
| Worst metric | context_recall |
| Dominant failure distribution | multi_hop |
| Cohen's κ | 0.75 |
| Adversarial pass rate | 18 / 20 |
| Guard P95 latency | 582 ms |

---

## Nhận xét & Cải tiến

> Hệ thống phân tách thành 3 Phase hoạt động rất hiệu quả, logic rõ ràng và dễ bảo trì. Việc kết hợp Presidio (bảo vệ bằng Regex tĩnh - rất nhanh) và NeMo Guardrails (bảo vệ ngữ nghĩa bằng LLM) giúp chặn đứng >90% các tấn công Prompt Injection và PII rò rỉ.
> Tuy nhiên, điểm yếu là NeMo Guardrails làm tăng độ trễ (latency) đáng kể. Nếu đưa lên Production thực tế, em sẽ đề xuất thay thế NeMo Guardrails LLM bằng một mô hình Classifier phân loại intent siêu nhẹ chuyên dụng (như DeBERTa hoặc SVM) để đưa độ trễ P95 xuống dưới 50ms.
