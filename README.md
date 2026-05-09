# Homework 3 — Survival Analysis

**Dataset:** Telecom customer churn (`telco.csv`, 1 000 rows, 15 columns)

---

## Overview

This project applies **Accelerated Failure Time (AFT) survival models** to model customer churn in a telecom dataset, estimates **Customer Lifetime Value (CLV)** per subscriber, and derives a data-driven retention budget.

---

## Structure

```
.
├── survival_analysis_homework.ipynb   # Main notebook (analysis + report)
├── telco.csv                          # Dataset
├── requirements.txt
├── fig1_aft_comparison.png            # All 3 AFT survival curves
├── fig2_coef_forest.png               # Weibull final model coefficients
├── fig3_clv_analysis.png              # CLV segment analysis
└── README.md
```

---

## Key Findings

| Model | AIC | Concordance |
|-------|-----|-------------|
| Weibull AFT | **3029.98** ✓ | 0.780 |
| Log-Normal AFT | 3033.23 | 0.782 |
| Log-Logistic AFT | 3035.94 | 0.781 |

**Selected model:** Weibull AFT (lowest AIC, interpretable hazard).

### Significant predictors (Weibull AFT, p < 0.05)

| Feature | Direction | Effect |
|---------|-----------|--------|
| Internet subscription | ↓ survival | Largest churn driver |
| Unmarried | ↓ survival | Less household inertia |
| Age | ↑ survival | Older = more stable |
| Years at address | ↑ survival | Life stability proxy |
| E/Plus/Total service | ↑ survival | vs. Basic (baseline) |

### CLV Summary

- **Median CLV:** $2,059  
- **Total portfolio CLV:** $2,372,777  
- **At-risk customers** (>20% churn in 12 months): 90  
- **Suggested annual retention budget:** ~$15,900 (20% of at-risk CLV)

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook survival_analysis_homework.ipynb
```

---

## Requirements

See `requirements.txt`.
