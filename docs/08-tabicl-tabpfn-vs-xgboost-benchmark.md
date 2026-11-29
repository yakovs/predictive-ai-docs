# 08. Independent Benchmark: TabICL and TabPFN vs. Tuned XGBoost

## Source

**Article:** [TabPFN and TabICL against tuned XGBoost: the model that does not train won on fourteen tables out of fourteen](https://efraingaray.com/en/blog/tabpfn-vs-xgboost/) by Efrain Garay.  
**Published:** 17 August 2026 (updated 18 August 2026)  
**Hacker News:** [news.ycombinator.com/item?id=49872864](https://news.ycombinator.com/item?id=49872864)  
**Reproducibility gist:** [https://gist.github.com/EfrainGaray/9811e47590d17bbe1e8ffaa01af460fe](https://gist.github.com/EfrainGaray/9811e47590d17bbe1e8ffaa01af460fe)

## Summary

An independent benchmark on 14 datasets from the Grinsztajn / inria-soda tabular benchmark suite (trimmed to 3,000 rows) found that tabular foundation models that never train on the target table outperformed tuned XGBoost.

### Key results
- **TabICL** (Inria SODA, BSD-licensed): 12 wins / 1 tie / 1 loss vs. tuned XGBoost by accuracy (mean Δ +0.0106). By AUC: **14/14 wins** (mean Δ +0.0114).
- **TabPFN 2.2.1**: 11 wins / 1 tie / 2 losses by accuracy (mean Δ +0.0075). By AUC: 13/14 wins (mean Δ +0.0089).
- TabICL was substantially faster (~0.8 s for most tables) than the XGBoost hyperparameter search (0.7–27 s).
- On a scale test with the jannis dataset, TabICL’s advantage held and even grew up to 32,000 rows.
- Performance degraded on very wide tables (e.g., Bioresponse with 419 columns).

### Methodology highlights
- Same 70/30 stratified split, 5 seeds (median reported), integer-encoded categoricals.
- XGBoost tuned via random search (25 combinations, 3-fold CV) optimized for accuracy.
- Hardware: RTX 4070 Ti SUPER (16 GB), PyTorch 2.9.1.
- TabPFN used was v2.2.1 (newer weights required an account at the time).

### Caveats noted by the author / HN discussion
- Binary classification only; no regression or multiclass.
- Main results at 3,000 rows; limited hyperparameter search for XGBoost; XGBoost not tuned for AUC.
- Minor data leakage from pre-split encoding/null-filling (affects all models equally).
- Some accuracy differences smaller than seed variance; AUC results more consistent.
- Wide-table degradation observed on a single dataset.

### Relevance
This independent measurement supports the core claim in this repository: for many small-to-medium IID tabular problems, a zero-tuning tabular foundation model (especially the fully open TabICL) can match or beat a carefully tuned gradient-boosted tree while being far simpler and often faster to deploy. It does not replace GBDTs for large-scale, high-latency-SLA, or heavily temporal workloads.

---

[ ← Back to README](../README.md)
