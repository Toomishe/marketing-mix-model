# Marketing Mix Modeling, Budget Optimization & Geo-Lift Validation

Which marketing channels actually drive sales, what does each return per dollar, and how should the budget be split?
This project builds a **marketing mix model (MMM)** from scratch, uses it for **attribution** and **budget optimization**,
and checks it with a simulated **geo-lift experiment** analyzed by **difference-in-differences**.

The data is simulated with a known ground truth (3 years of weekly sales; TV, paid search, social and display spend;
trend, seasonality, promotions, holidays), so every estimate can be graded against the real answer.

## Method

- **Adstock** (carry-over): part of each week's ad effect lingers into following weeks (geometric decay).
- **Saturation** (diminishing returns): Hill curve per channel.
- **Estimation:** channel shape parameters found by global search (`scipy` differential evolution); effect sizes solved
  by bounded least squares with non-negative media effects. Controls: intercept, trend, Fourier seasonality, promo, holiday.
- **Validation:** time-based split, last 26 weeks held out.
- **Budget optimization:** constrained optimization (SLSQP) of channel spend at a fixed total budget, each channel within
  50–150% of current spend; the recommendation is then scored on the *true* response.
- **Geo-lift experiment:** 100 markets, 50 randomized to double social spend for 12 weeks; per-capita
  difference-in-differences with a market-level bootstrap 95% CI, compared with the MMM's predicted lift.

## Results

| Check | Result |
|---|---|
| Holdout accuracy (26 unseen weeks) | MAPE **2.1%**, R² **0.92** |
| Share of sales driven by media | estimated **33.3%** vs true 32.2% |
| Carry-over for TV | estimated **0.60** vs true 0.60 |
| Budget reallocation (same total budget) | model predicted +$301k; **true gain +$243k (+0.9% of annual sales)** |
| Geo-lift experiment (social) | DiD **$78k** (95% CI $39k–$117k); true lift $55k; MMM predicted $111k |

| Channel | Estimated ROI | True ROI |
|---|---|---|
| TV | 3.50 | 3.11 |
| Paid search | 3.21 | 3.50 |
| Social | 1.29 | 1.82 |
| Display | 1.62 | 0.70 |

![ROI estimated vs true](roi_estimated_vs_true.png)
![Response curves](response_curves.png)
![Sales decomposition](sales_decomposition.png)

## What this shows

- The model forecasts well and recovers the overall media impact and the strongest channels (TV, search).
- Small channels are hard to separate: **display's ROI is overestimated by more than 2×**, even with good overall fit.
  Accurate total fit does not guarantee accurate attribution.
- The budget recommendation still improves real sales, because it moves money toward the channels the model gets right.
- The experiment detects a real social lift; the MMM's prediction sits at the top of the experiment's interval,
  overstating the true effect about 2×. In practice this is why MMMs are **calibrated with experiments**.

## Limitations and next steps

- Simulated data is cleaner than real data (no correlated spend shocks, competitors or missing variables).
- Point estimates only; a Bayesian MMM (PyMC-Marketing, Google Meridian) would add uncertainty and let experiment results
  enter as priors.
- Constant effects over time; no channel interactions.

## Run

`pip install numpy pandas scipy matplotlib` then open `marketing_mix_model.ipynb` (runs on CPU in about a minute).
