# Commodity price direction and substitution analysis

**Machine learning adds nothing to a one-line price rule. The spread between the oils mean-reverts.**

![Coconut minus palm kernel oil spread, 1996 to 2026](outputs/figures/fig2_spread.png)

An analysis of whether a lauric-oils importer can time purchases from a price forecast, and
whether the coconut / palm kernel oil spread is stable enough to guide feedstock choice.
Built on 66 years of World Bank Pink Sheet monthly commodity prices.

The short version: **a random forest adds nothing to a one-line momentum rule.** That rule is
right 59% of the time over 668 months, but this may partly reflect the use of monthly average
prices, so it should not be read as a tradable signal. The relative price between the two oils,
however, does mean-revert, with a measurable half-life.

---

## Findings

| | Result |
| --- | --- |
| **Walk-forward, 668 months (1971–2026)** | forest **58.1%**, momentum **59.0%** → −0.9 points, or **−0.33 standard errors** |
| Original single split, 158 months (2013–2026) | forest 58.9%, momentum 57.6% → +1.3 points, or +0.23 standard errors |
| What changed | the margin **reversed**, and neither gap is distinguishable from zero. Refitted monthly, the forest only ties momentum on the original 158 months |
| ADF on the coconut oil price | −2.603, p = 0.0924 → **not rejected at 5%**, though it would be at 10% (369 months from 1996) |
| ADF on the coconut − palm kernel spread | −6.029, p < 0.0001 → **stationary** |
| Mean-reversion half-life of the spread | **5.5 months** toward ≈ USD 62/tonne (r² = 0.056) |
| Correlation of monthly changes | 0.819, versus 0.068 for coconut oil and beef |

Four details worth the click:

**The models did not fail, they reproduced the baseline.** Both place their largest weight on
the current month's return, and the random forest agrees with the one-line momentum rule on
88.6% of test months. It rediscovered the baseline and then added noise.

**The null result is not an artefact of 2013–2026.** Notebook 05 refits the forest every month
on all earlier data and predicts the next one, starting from a 120-month training set. Over 668
predictions the forest beats momentum in 12 calendar years, loses in 15 and ties in 29, and the
two agree on 90.1% of months. Momentum leads in four of the six decades:

| Decade | Months | Random forest | Momentum |
| --- | --- | --- | --- |
| 1971–79 | 108 | 59.3% | 58.3% |
| 1980–89 | 120 | 58.3% | 60.8% |
| 1990–99 | 120 | 53.3% | 54.2% |
| 2000–09 | 120 | 60.0% | 64.2% |
| 2010–19 | 120 | 56.7% | 54.2% |
| 2020–26 | 80 | 62.5% | 63.8% |

The forest's 1.3-point edge on the single split does not survive on its own test window either:
refitted monthly, it ties momentum at 57.6% over the same 158 months. Nor does its deficit come
from the early years, when training data were thin: it is 0.6 points before 1998 and 1.2 points
from 1998 onwards. Training on only the most recent 120 months gives 57.6%, no better than using
the full history.

**The 0.65 threshold helps less than it first appeared to.** On the single split, buying only when
the forest gave at least a 65% chance of a rise was right 76.9% of the time (26 signals). Across all
668 walk-forward months it is right 65.7% of the time (108 signals), and 63.5% on the 510 months
before the original test window. That beats chance, but every signal falls in a month when momentum
also says "up", and an advantage over momentum (58.7% on its own "up" calls) is not established.

**The signal is least reliable exactly when it looks most attractive.** The spread currently
sits at the 1.1st percentile of its history with its sign inverted, which mean reversion says
should close. But the 24-month rolling correlation has collapsed to 0.387, meaning the
substitution mechanism that would close it is not currently working.

![24-month rolling correlation of monthly changes](outputs/figures/fig3_rollcorr.png)

## What this means for a buyer

Do not time purchases from the models: a one-line momentum rule already does as well, and the
models mostly rediscover it. Watch the coconut minus palm kernel spread instead, and act on it only
once the 24-month correlation is back above 0.5. At **0.387** in September 2026 it is not, so the
current unusually negative spread is a monitoring signal rather than an instruction to switch
feedstock.

---

## Repository

```
notebooks/
  01_load_and_clean.ipynb        read the workbook, reshape wide → long
  02_target_and_baseline.ipynb   define the target, build features, set the baseline
  03_models.ipynb                logistic regression + random forest, threshold sweep
  04_spread_and_charts.ipynb     ADF tests, mean reversion, rolling correlation, figures
  05_walk_forward.ipynb          monthly refit from 1971, 0.65 threshold test, ADF
data/raw/                        the source workbook
data/processed/                  intermediate CSVs written by notebook 01 and 02
outputs/figures/                 the four figures
report/                          the full 16-page write-up (PDF), revised December 2026
```

## Running it

```bash
pip install -r requirements.txt
jupyter lab
```

Open each notebook **from inside `notebooks/`** and use Restart Kernel and Run All, in order
01 → 05. The notebooks use relative paths (`../data/raw/`), so running them from the repository
root will not resolve the data files. Notebook 05 refits the forest over 1,300 times and takes
about five minutes.

## Data

World Bank, *Commodity Markets: Pink Sheet* historical monthly series, October 2026 release.
<https://www.worldbank.org/en/research/commodity-markets>

4,160 oil-month observations across seven vegetable oil series, January 1960 to September 2026.
The series start on different dates, so the coconut / palm kernel comparison runs on their 369
overlapping months rather than the full history.

Prices are international benchmark quotations in USD per tonne. They are not landed costs:
freight, duty, grade and FX sit between these numbers and an actual purchase.

## What I would do next

The report's limitations section doubles as the backlog. Its walk-forward and threshold items
are now done, in notebook 05 and the December 2026 revision of the report. Still open:

- **A proper cointegration test.** The current spread assumes a 1:−1 ratio by subtraction.
  Engle-Granger or Johansen would estimate the ratio instead of imposing it.
- **Rupee terms.** The analysis is in USD. An Indian importer pays in INR, and USD/INR
  movement can reverse a benchmark advantage.
- **Regime gating.** Test the report's own recommendation: act on the spread only when the
  rolling correlation is above 0.5.
