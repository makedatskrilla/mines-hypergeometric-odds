# Mines Hypergeometric Odds: Exact 5x5 Grid Multipliers and Variance

A static data project covering exact combinatorics for a standard 5x5 (25 tile) Mines casino grid across all 300 valid mine and pick combinations. Every probability, multiplier, standard deviation and session metric is computed in Python from exact binomial coefficients and verified by Monte Carlo simulation.

Live page: https://makedatskrilla.github.io/mines-hypergeometric-odds/

## Key findings (25 tile grid, 1% house edge)

- Every setup has the exact same expected loss of 10.00 units per 1,000 units wagered at a 1% house edge, regardless of mine count or how many tiles are revealed.
- Symmetry: choosing `m` mines and revealing `k` safe tiles gives the exact same survival probability, fair multiplier and standard deviation as choosing `k` mines and revealing `m` safe tiles (for example, 3 mines with 5 picks and 5 mines with 3 picks both have 49.5652% survival, 2.0175x fair multiplier, 1.9974x at 1% edge and SD 0.9986).
- At 1 mine and 1 pick (96.00% survival), standard deviation is 0.2021 per round, so expected loss equals one standard deviation after just 408 rounds, and only 5.80% of 1,000 round sessions finish ahead.
- At 20 mines and 2 picks (3.3333% survival), standard deviation is 5.3313 per round, so expected loss takes 284,229 rounds to equal one standard deviation, and 47.73% of 1,000 round sessions finish ahead.

## Files

- `index.html`: full tables, formulas, symmetry proof, session odds and methodology with inline CSS.
- `data/mines-hypergeometric.csv`: all 300 `(mines, picks)` combinations for 1 to 24 mines on a 25 tile grid, with exact survival probability, fair multiplier, multipliers at 0.1%, 1% and 2% house edge, and per round SD.
- `data/mines-session-summary.csv`: 20 common setups with exact 1,000 round ahead probability, rounds until expected loss equals one SD, and 100,000 round Monte Carlo checks (all within 1.73 standard errors).
- `LICENSE`: Creative Commons Attribution 4.0 International.
- `sitemap.xml`, `robots.txt`, `.nojekyll`: static Pages configuration.

## Related

- Kaggle dataset: https://www.kaggle.com/datasets/makedatskrilla/mines-hypergeometric-odds-and-multipliers
- Kaggle notebook: https://www.kaggle.com/code/makedatskrilla/mines-hypergeometric-odds-in-python
- House Edge Index: https://makedatskrilla.github.io/house-edge-index/
- Interactive reference calculator: https://whyduel.com/mines-calculator

## License

Data and page text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Not affiliated with, endorsed by or operated by any casino.
