# Machine Learning for Stock Ranking

Can machine-learned stock rankings improve on a market-cap-weighted portfolio of large U.S. stocks? This study ranks the 300 largest eligible securities at each month-end, forms portfolios from the rankings, and measures their next-month returns after trading costs.

## Results

Out-of-sample returns cover 251 months from February 2005 through December 2025. The comparison below uses a 10 basis point one-way fee and treats missing returns on held positions as a full loss.

| Portfolio | Annualized net return | Maximum drawdown | Annualized Sharpe |
| --- | ---: | ---: | ---: |
| All 300 stocks, market-cap weighted | 9.27% | −51.37% | 0.68 |
| Expanding-window XGBoost, top 20, equal weight | 10.32% | −52.11% | 0.57 |
| Expanding-window XGBoost, top 20, market-cap weighted | 14.80% | −56.64% | 0.72 |
| Ten-year rolling XGBoost, top 3, market-cap weighted (exploratory) | **18.18%** | −64.34% | 0.74 |

![Growth of one dollar in the top-three and top-20 XGBoost portfolios and the 300-stock benchmark](figures/cumulative_wealth.png)

The ten-year rolling top-three portfolio had the highest annualized net return among the 617 strategies evaluated under these assumptions. It was selected after reviewing the backtest and had the deepest drawdown of the portfolios shown above. For the prespecified **equal-weight** top-20 comparison, the 95% paired block bootstrap interval for the annualized return difference included zero.

## Method

- At each month-end, use contemporaneous market capitalization to define the stock universe. Join published Open Source Asset Pricing (OSAP) signals by security and signal month, and use the following month's realized return to evaluate holdings.
- Compare expanding and ten-year rolling training histories. Each test year uses prior validation months to tune ranking models by monthly NDCG@30. Refit on available history before scoring that year's stocks.
- Compare XGBoost and LightGBM ranking and regression models, other baselines, and the effect of adding out-of-sample Ridge predictions. Evaluate market-cap, equal-weight, rank-weight, and other portfolio rules across fee and missing-return scenarios.

This is an independent extension of [*ML-based Alpha Ranking and Portfolio Optimization*](https://tfa-epfl.ch/research/papers/ml_alpha_ranking_portfolio.pdf) by François Goybet, Gavriil Kharkhordine, and Haocong Li. The study focuses on ranking and portfolio rules. The historical period was examined during prior experiments, and the OSAP release still needs a full point-in-time audit. Simulated returns assume idealized month-end execution.

## Run the notebook

[Open the notebook](ml_stock_ranking.ipynb) to read the code and view saved aggregate results from the completed full run. To reproduce the analysis locally, follow the [data setup guide](data/README.md), then run these commands from the repository root with Python 3.14.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m notebook ml_stock_ranking.ipynb
```

On Windows PowerShell, activate the environment with `& .\.venv\Scripts\Activate.ps1`. The dependency versions record the original macOS ARM64 run on Python 3.14.6. If a tree library reports a missing OpenMP library on macOS, install the runtime into your environment and restart the kernel. [LightGBM installation guide](https://lightgbm.readthedocs.io/en/stable/Installation-Guide.html)

The notebook starts with `MODE = "smoke"` for a one-year end-to-end check with a smaller search. Both modes use the local research inputs. Change to `MODE = "full"`, save, and run all cells for the complete experiment. The archived run took about 35 hours on an Apple Silicon laptop. The full run writes model checkpoints and results to the local `runs/` directory. Keep `RESUME = True` to resume an unchanged run, or set `RESUME = False` to create a fresh run after editing the configuration.
