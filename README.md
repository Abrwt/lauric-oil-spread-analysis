# Commodity price direction and substitution analysis

**The price is a random walk. The spread is not.**

An analysis of whether a lauric-oils importer can time purchases from a price forecast, and
whether the coconut / palm kernel oil spread is stable enough to guide feedstock choice.
Built on 66 years of World Bank Pink Sheet monthly commodity prices.

The short version: **the forecasting question has no answer, and the project proves why
rather than just reporting a low score.** The relative price between the two oils, however,
does mean-revert, with a measurable half-life.

---

## Findings

| | Result |
| --- | --- |
| Random forest, next-month direction | 58.9% on a 158-month out-of-sample test |
| Momentum baseline (same direction as this month) | **57.6%** |
| Margin | +1.3 points, or **0.23 standard errors** — indistinguishable from noise |
| ADF on the coconut oil price | −2.603, p = 0.0924 → **cannot reject a random walk** |
| ADF on the coconut − palm kernel spread | −6.029, p < 0.0001 → **stationary** |
| Mean-reversion half-life of the spread | **5.5 months** toward ≈ USD 62/tonne (r² = 0.056) |
| Correlation of monthly changes | 0.819, versus 0.068 for coconut oil and beef |

Two details worth the click:

**The models did not fail, they reproduced the baseline.** Both place their largest weight on
the current month's return, and the random forest agrees with the one-line momentum rule on
88.6% of test months. It rediscovered the baseline and then added noise.

**The signal is least reliable exactly when it looks most attractive.** The spread currently
sits at the 1.1st percentile of its history with its sign inverted, which mean reversion says
should close. But the 24-month rolling correlation has collapsed to 0.387, meaning the
substitution mechanism that would close it is not currently working.

---

## Repository

```
notebooks/
  01_load_and_clean.ipynb        read the workbook, reshape wide → long
  02_target_and_baseline.ipynb   define the target, build features, set the baseline
  03_models.ipynb                logistic regression + random forest, threshold sweep
  04_spread_and_charts.ipynb     ADF tests, mean reversion, rolling correlation, figures
data/raw/                        the source workbook
data/processed/                  intermediate CSVs written by notebook 01 and 02
outputs/figures/                 the four figures
report/                          the full 15-page write-up (PDF)
```

## Running it

```bash
pip install -r requirements.txt
jupyter lab
```

Open each notebook **from inside `notebooks/`** and use Restart Kernel and Run All, in order
01 → 04. The notebooks use relative paths (`../data/raw/`), so running them from the repository
root will not resolve the data files.

## Data

World Bank, *Commodity Markets: Pink Sheet* historical monthly series, October 2026 release.
<https://www.worldbank.org/en/research/commodity-markets>

4,160 oil-month observations across seven vegetable oil series, January 1960 to September 2026.
The series start on different dates, so the coconut / palm kernel comparison runs on their 369
overlapping months rather than the full history.

Prices are international benchmark quotations in USD per tonne. They are not landed costs:
freight, duty, grade and FX sit between these numbers and an actual purchase.

## What I would do next

The report's limitations section doubles as the backlog:

- **Walk-forward evaluation.** One 80/20 time split reports one window. Re-fitting on an
  expanding window and testing on each subsequent year would show whether the null result
  holds across market regimes or is an artefact of 2013–2026.
- **A proper cointegration test.** The current spread assumes a 1:−1 ratio by subtraction.
  Engle-Granger or Johansen would estimate the ratio instead of imposing it.
- **Out-of-sample threshold validation.** The 0.65 decision threshold was evaluated on the
  same 158 months it is reported on.
- **Rupee terms.** The analysis is in USD. An Indian importer pays in INR, and USD/INR
  movement can reverse a benchmark advantage.
- **Regime gating.** Test the report's own recommendation: act on the spread only when the
  rolling correlation is above 0.5.
