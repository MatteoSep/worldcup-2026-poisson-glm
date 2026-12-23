# World Cup 2026 goals: Poisson GLM vs Ridge vs Lasso

Predicting goals scored in FIFA World Cup 2026 matches with a Poisson GLM, and comparing the unpenalised maximum-likelihood fit with L2 (Ridge) and L1 (Lasso) penalised versions.

Honours Programme in Statistics (Percorso d'Eccellenza), Sapienza University of Rome, A.Y. 2025/26, supervised by Prof. Andrea Tancredi.
Authors: Leonardo Costa, Massimo Martinelli, Matteo Sepirsi Consalvi.

## Setup

- **Unit:** the (team, match) dyad, two rows per match. Response: goals scored in 90 minutes.
- **Estimation sample:** 100 matches up to the quarter-finals (200 rows). **Forecast:** the two semi-finals, solved analytically on a Poisson score grid (no simulation).
- **Covariates:** 20 candidates, mostly team-minus-opponent differences (Elo, FIFA points, squad market value, players in top-5 leagues, host nation, ...) plus match-level terms such as venue altitude, filtered for missing values, constant columns and collinearity (condition number, VIF).
- **Models:** Poisson GLM (ML), Ridge and Lasso via the `penalized` package, λ chosen by 10-fold grouped cross-validation (folds by match, so both rows of a match stay together).
- **Comparison:** cross-validated log-likelihood and out-of-sample Ranked Probability Score (RPS) on a walk-forward split, with paired tests on per-match RPS differences.
- **Robustness:** team fixed effects, residual over-dispersion check, sensitivity to fold seed and to covariate sets, and an independent re-implementation of the Lasso with `optim`.

## Main result

The Lasso is the selected model: it keeps 4 of 20 covariates (FIFA points, log squad value, number of players in top-5 leagues, host nation), λ₁ ≈ 19.5.
Cross-validated log-likelihood (higher is better): GLM −291.60, Ridge −285.45, Lasso −283.93.
The two metrics (CV likelihood and RPS) do not fully agree; the report explains why.

<p>
<img src="docs/lasso_path.png" width="48%" alt="Lasso coefficient path">
<img src="docs/coefficients_glm_ridge_lasso.png" width="48%" alt="Coefficients under GLM, Ridge and Lasso">
</p>

*Left: Lasso path, with the CV-chosen λ₁ keeping four covariates. Right: standardised coefficients. The GLM does not shrink, Ridge shrinks everything, the Lasso selects.*

<img src="docs/semifinal_score_grid.png" width="40%" alt="Predicted score grid for a semi-final">

*Analytic Poisson score grid for a semi-final (probabilities in %).*

## Repository layout

```
worldcup_2026_poisson_glm.Rmd   full analysis (R Markdown, commented in Italian)
data/dati_mondiali_2026.csv     match-level dataset, 204 rows
report/                         rendered HTML and PDF report
docs/                           figures used in this README
```

## Reproduce

```r
install.packages(c("penalized", "rmarkdown"))
rmarkdown::render("worldcup_2026_poisson_glm.Rmd")
```

Seed is fixed in Section 0 (`20260713`). Plot labels and comments are in Italian.
