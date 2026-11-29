# OSS Simplified Prototype Plan

**Goal**: Build a minimal, primarily open-source prototype that demonstrates the hybrid pattern (entity-level tabular prediction with TabICLv2) on readily available public datasets. Start simple: single-table entity grain, no complex relational feature synthesis yet.

## Recommended Starting Datasets (Ready-to-Use, Entity-Level)

These are small-to-medium tabular datasets that fit TabICLv2’s sweet spot, are publicly available via OpenML / sklearn / Hugging Face / Kaggle, and map to real business use cases (churn, risk, income).

| Priority | Dataset | OpenML / Source | Rows | Features | Task | Why Good for Prototype | License Notes |
|----------|---------|-----------------|------|----------|------|------------------------|---------------|
| 1 | **Bank Customer Churn** | OpenML 46911 / Kaggle | ~10k | 11 | Binary classification | Classic churn; small, clean, entity-level (customer). Perfect first demo. | Commonly used publicly |
| 2 | **Telco Customer Churn** | Hugging Face `scikit-learn/churn-prediction` or IBM sample | ~7k | ~20 | Binary classification | Very popular; mixed numeric/categorical; good for SHAP demo. | Public sample |
| 3 | **Adult Income** | OpenML 179 / UCI | ~48k | 15 | Binary classification | Standard tabular benchmark; larger but still manageable; demographic features. | UCI / OpenML |
| 4 | **German Credit** | OpenML 31 / UCI | 1k | 21 | Binary classification | Credit risk classic; tiny, fast iteration. | UCI |
| 5 | **California Housing** | sklearn | ~20k | 8 | Regression | Simple regression baseline. | sklearn |
| 6 | **HELOC / Home Equity** | OpenML 45553 | ~10k | 24 | Binary classification | Real-world credit risk style. | Public research |

### Why these?
- All are **entity-grain** (one row = one customer/loan/person) — no need for event aggregation yet.
- Fit comfortably in TabICLv2 context (well under 100k rows).
- Public, downloadable with `sklearn` / `openml` / `huggingface_hub` in a few lines.
- Cover the exact use cases from the docs (churn, credit/risk).

## eBay-Related Options: Predicting Interest in Types of Goods

Public eBay datasets are more limited (many are scraped listings or commercial) but usable for marketplace-style interest/demand prediction. Treat a **listing** or **category snapshot** as the entity grain.

| Option | Source | Approx. Size | Potential Target | Notes |
|--------|--------|--------------|------------------|-------|
| **eBay Product Listings (sample)** | Kaggle (PromptCloud / various) | 30k+ sample | Sold / high watchers / competitive auction | Product features (category, price, condition, seller rating) → interest proxy. |
| **eBay 2023-2024 Transactions** | Kaggle (to6kokukata) | ~53k products | Demand / sell-through | Listing + transaction info for popular items. |
| **UCI Shill Bidding** | UCI / OpenML-style | ~6k | Shill vs normal (or interest proxy) | Auction features; smaller, clean. |
| **Online Auctions (book datasets)** | Kaggle / modelingonlineauctions.com | Small per category | Closing price / competitiveness | Cartier, Xbox, etc. — good for auction dynamics. |
| **eBay Germany Used Cars** | Kaggle | ~50k | Price or sell probability | Cleaned vehicle listings. |

**How it maps to the architecture**:
- Entity = listing or product category.
- Features = category, price band, condition, seller metrics, timing, item specifics.
- Target = binary “high interest” (e.g. sold within window, >N watchers, competitive bids) or regression on sold quantity / price.
- Still fully compatible with TabICLv2 on a single table after light aggregation.

These are secondary to the clean OpenML churn/credit sets for a first prototype, but excellent for a second iteration focused on marketplace demand.

## Simplified Architecture for V0 Prototype

1. **Data loading** — Download via OpenML or Hugging Face datasets.
2. **Minimal preprocessing** — Let TabICLv2 handle missing values, categoricals, scaling (or light pandas cleaning).
3. **Train/test split** — Simple random or temporal if timestamps exist (most of these are static).
4. **Model** — `TabICLClassifier` (or Regressor) with `softmax_temperature=1.0`.
5. **Baseline** — Compare against LightGBM / CatBoost (zero or light tuning).
6. **Explainability** — Use `tabicl.shap` if available.
7. **Output** — Probabilities + top features; optional simple SQL-style write of predictions.

No LLM orchestrator, no multi-table Rel, no FAISS yet. Pure TFM + optional GBDT router on one table.

## Next Steps (Implementation Branch)

- [ ] Add a minimal Python script or notebook (`prototype/churn_tabicl.py` or Colab-ready notebook).
- [ ] Requirements: `tabicl`, `scikit-learn`, `openml`, `lightgbm`, `pandas`.
- [ ] Evaluation: AUC, log-loss, calibration (ECE or reliability diagram).
- [ ] Later: add a second dataset, simple feature importance comparison, and a tiny MCP-style prediction spec stub.
- [ ] Optional: experiment with an eBay listing dataset for demand/interest prediction.

## How to Get the Data Quickly

```python
import openml
# Bank Customer Churn
dataset = openml.datasets.get_dataset(46911)
X, y, _, _ = dataset.get_data(target=dataset.default_target_attribute)

# Or Adult
dataset = openml.datasets.get_dataset(179)
```

Or via Hugging Face:
```python
from datasets import load_dataset
ds = load_dataset("scikit-learn/churn-prediction")
```

---

This keeps the first prototype **OSS-only**, simple, and runnable in minutes on a laptop or free Colab GPU.
