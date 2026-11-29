# Predictive AI: Forward-Looking Statistical Inference

A technical documentation repository covering **Tabular Foundation Models (TFMs)**—specifically **TabPFN** (Prior Labs / SAP) and **TabICLv2** (Inria SODA)—and how to pair them with **Frontier LLMs + SQL** in production for forward-looking statistical inference.

---

## Core Thesis

Separate **backward-looking semantic retrieval** from **forward-looking statistical inference**:

- **Frontier LLM + Governed Semantic Layer + SQL:** Answers *what happened* across billions of exact records, scopes entity cohorts, and synthesizes operator-facing briefs.
- **Tabular Foundation Models (`TabPFN-Rel` / `TabICLv2`) + GBDT Router:** Answers *what is likely to happen next* with calibrated probabilities, leak-free point-in-time relational features, and zero (or minimal) manual hyperparameter tuning.

```mermaid
flowchart LR
    L1[Layer 1: RDBMS / Lakehouse + Governed Semantic Layer] --> L2[Layer 2: Frontier LLM + MCP Orchestrator]
    L1 --> L3[Layer 3: Point-in-Time Relational Feature Extraction]
    L2 -->|Structured Prediction Spec| L3
    L3 -->|Entity-Grain Feature Table| L4[Layer 4: Adaptive Model Router<br/>TabICLv2 / TabPFN-3.5 / GBDT]
    L4 --> L5[Layer 5: OOT Validation, Calibration & SHAP Gate]
    L5 --> L6[Layer 6: Operational SQL Writeback<br/>ml_predictions]
    L6 -->|Joined Context + Drivers| L2
```

---

## Grok Analysis & Amendments

This repository originated from a Gemini-generated outline. The core thesis and six-layer architecture are sound and production-relevant. Key strengths:

- Clear separation of descriptive (LLM + SQL) vs. predictive (TFM) responsibilities.
- Strong emphasis on temporal hygiene / anti-leakage and licensing realities.
- Practical adaptive router that defaults to GBDTs at scale or under tight latency SLAs.
- Recognition that entity-level rollups (not raw events) are the right grain for TFMs.

### Suggested Amendments & Additions

1. **Acquisition timing**: SAP completed the acquisition of Prior Labs in **July 2026** (not May). Prior Labs continues operating somewhat independently while SAP invests heavily.
2. **TabPFN-4 status (as of late Nov 2026)**: Training finished; sub-quadratic architecture targeting 10M rows. Still in preview/waitlist for most users—treat production claims carefully until generally available.
3. **Production monitoring & drift**: Add continuous monitoring for concept drift, calibration decay, and feature distribution shifts. OOT validation at training time is necessary but not sufficient.
4. **Cost & serving economics**: Explicitly compare GPU memory/time costs of TFM in-context learning vs. CPU tree serving. Distillation or FAISS+localized ICL are often the only viable paths for high-QPS online scoring.
5. **Security, privacy & governance**: Semantic layer + prediction specs should enforce column-level access controls, PII masking, and audit logging of every prediction request. Model cards and lineage for every deployed checkpoint.
6. **Code & operational examples**: Pure architectural docs benefit from concrete SQL feature-extraction patterns, TabICLv2/TabPFN usage snippets, and MCP tool schemas.
7. **Alternative OSS TFMs**: Keep TabICLv2 as the primary permissive default; also evaluate TabDPT, Mitra, and SAP-RPT-1-OSS for specific regimes (text-heavy, small-data, etc.).
8. **Evaluation rigor**: Prefer public benchmarks (TabArena, BeyondArena, TALENT) plus internal OOT holdouts. Reported win rates are useful but should be reproduced on your data distribution.

These amendments are reflected in the updated documents below.

---

## Documentation Index

| # | Document | Summary |
| :-: | :--- | :--- |
| 01 | [Tabular Data & Prior Labs (TabPFN Overview)](docs/01-tabular-data-and-tabpfn-overview.md) | Tabular data fundamentals, Prior Labs background (acquired by SAP in July 2026), and the TabPFN v2 through v4 model lineup. |
| 02 | [Frontier LLMs + SQL vs. TabPFN](docs/02-frontier-llms-sql-vs-tabpfn.md) | Side-by-side comparison of descriptive analytics vs. predictive modeling, why LLM-only prediction fails, and the hybrid orchestration pattern. |
| 03 | [Scaling Limits, Row Constraints & Workarounds](docs/03-scaling-limits-and-workarounds.md) | The quadratic context window wall, why entity rollups reduce scale pressure, practical row cutoffs, and million-row workarounds (FAISS retrieval, ensembling, distillation). |
| 04 | [Open-Source Licensing & Commercial Alternatives](docs/04-licensing-and-oss-alternatives.md) | Prior Labs code vs. weight licensing breakdown and fully permissive commercial alternatives (`TabICLv2`, `TabDPT`, `Mitra`, `SAP-RPT-1-OSS`). |
| 05 | [TabICLv2 vs. TabPFN-3.5: Technical & Benchmark Comparison](docs/05-tabiclv2-vs-tabpfn-3-5-comparison.md) | Deep dive into architectures, late-2026 head-to-head benchmark win rates, clinical calibration caveats (`softmax_temperature`), VRAM/throughput, and licensing. |
| 06 | [Hybrid LLM + TFM Production Blueprint](docs/06-hybrid-llm-tfm-production-blueprint.md) | Six-layer reference architecture, adaptive model routing table, serving patterns (batch & KV-cache online), validation gates, and production anti-patterns. |
| 07 | [Implementation Notes & Code Patterns](docs/07-implementation-notes.md) | Concrete SQL point-in-time feature patterns, TabICLv2 / TabPFN usage snippets, MCP tool schema sketch, and monitoring checklist. |
| 08 | [Independent Benchmark: TabICL & TabPFN vs. Tuned XGBoost](docs/08-tabicl-tabpfn-vs-xgboost-benchmark.md) | Efrain Garay’s Aug 2026 independent benchmark: TabICL won 14/14 by AUC (and 12/14 by accuracy) against tuned XGBoost on the Grinsztajn suite. Zero-tuning TFMs competitive on small-to-medium IID tables. |

---

## Quick Decision Guide

| Training Table Size & Constraints | Recommended Engine | Notes |
| :--- | :--- | :--- |
| **< 10K rows** (IID, commercial OSS) | **TabICLv2** (or TabPFN v2 w/ attribution) | Zero tuning; strong small-data generalization; BSD-3-Clause weights. |
| **< 100K rows** (Licensed enterprise / R&D / text-rich) | **TabPFN-3.5 / TabPFN-3.5-Plus** (with TabPFN-Rel) | Top benchmark accuracy; native KV-cache for fast online scoring. |
| **10K–100K rows** (Commercial OSS) | **Validation-picked Router:** TabICLv2 vs. LightGBM/CatBoost | Benchmark on out-of-time validation fold; keep winner per task. |
| **> 100K rows**, heavy temporal drift, or < 5ms CPU SLA | **LightGBM / CatBoost / XGBoost** | Linear scaling, low-cost CPU serving, native million-row split handling. |
| **Million-row tables** wanting TFM accuracy (OSS) | **Localized k-NN (FAISS) + TabICLv2** or **Distillation to LightGBM** | Retrieve top 5K–10K neighbors per query or distill BSD-licensed TabICLv2 soft labels. |

---

## Official Resources

- TabPFN / Prior Labs: https://priorlabs.ai · https://docs.priorlabs.ai · https://github.com/PriorLabs/TabPFN
- TabICLv2 / Inria SODA: https://github.com/soda-inria/tabicl · arXiv:2602.11139
- SAP AI Core TabPFN integration announcements (2026)

---

## Repository Layout

```text
predictive-ai-docs/
├── README.md
├── .gitignore
└── docs/
    ├── 01-tabular-data-and-tabpfn-overview.md
    ├── 02-frontier-llms-sql-vs-tabpfn.md
    ├── 03-scaling-limits-and-workarounds.md
    ├── 04-licensing-and-oss-alternatives.md
    ├── 05-tabiclv2-vs-tabpfn-3-5-comparison.md
    ├── 06-hybrid-llm-tfm-production-blueprint.md
    ├── 07-implementation-notes.md
    └── 08-tabicl-tabpfn-vs-xgboost-benchmark.md
```

License: Documentation is provided under MIT. Model weights and code follow their respective licenses (see doc 04).
