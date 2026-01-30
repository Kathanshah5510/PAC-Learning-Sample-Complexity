# PAC Learning & Sample Complexity

Empirical study of PAC (Probably Approximately Correct) learning theory — verifying the relationship between sample size, noise level, empirical error, and true error for a threshold classifier.

## Overview

| Component | Details |
|-----------|---------|
| **Classifier** | Threshold classifier: h(x) = 1[x > 0] |
| **Data Distribution** | X ~ N(0,1), labels flipped with probability η |
| **Noise Levels (η)** | 0, 0.1, 0.2, 0.4 |
| **Sample Sizes (n)** | 10, 20, 50, 100, 500, 1000 |
| **Trials** | 50 independent runs per (η, n) pair |

## Theory

For a threshold classifier with noise η, the **Bayes error** is:
$$\epsilon^* = \eta$$

The **true error** at noise level η converges to η as n → ∞. The **empirical error** is an unbiased estimator of the true error:
$$\mathbb{E}[\hat{\epsilon}_n] = \epsilon^*$$

PAC learning guarantees that with probability 1 - δ:
$$|\hat{\epsilon}_n - \epsilon^*| \leq \sqrt{\frac{\log(2/\delta)}{2n}}$$

## Key Results

| n | η = 0 | η = 0.1 | η = 0.2 | η = 0.4 |
|---|-------|---------|---------|---------|
| **Empirical Error** | | | | |
| 10 | ≈ 0.00 | ≈ 0.10 | ≈ 0.20 | ≈ 0.40 |
| 100 | ≈ 0.00 | ≈ 0.10 | ≈ 0.20 | ≈ 0.40 |
| 1000 | ≈ 0.00 | ≈ 0.10 | ≈ 0.20 | ≈ 0.40 |
| **True Error** | 0.00 | 0.10 | 0.20 | 0.40 |

> At small n, empirical error is a high-variance estimate of true error. Variance shrinks as O(1/√n) — matching the PAC bound.

## Observations

- **η = 0**: Empirical and true error both → 0. Perfect separation.
- **η > 0**: Both errors → η. Classifier cannot beat Bayes error.
- **Small n, high η**: Wide gap between empirical and true error due to sample noise.
- **Large n**: Empirical error concentrates around true error — PAC bound tightens.

## Repository Structure

```
.
├── PAC_Learning_Sample_Complexity.ipynb   # Full experiments & analysis
├── requirements.txt
└── .gitignore
```

## Setup

```bash
pip install -r requirements.txt
jupyter notebook PAC_Learning_Sample_Complexity.ipynb
```

## Requirements

- Python 3.8+
- NumPy, Matplotlib
