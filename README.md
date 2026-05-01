# Supplementary Materials
**Anchored at Fifty-Fifty: How LLM Agents Bargain Across Providers**
ICIS 2026 short-paper submission

This folder contains everything needed to reproduce the paper's numerical
results and Figure 2 from the raw experimental data.

## Folder structure

```
Supplementary Materials/
├── README.md                       (this file)
├── code/
│   └── analysis.ipynb              Reproduces every paper number + Figure 2
├── data/
│   ├── results_setting1_rubinstein.json     N = 426 negotiations (baseline)
│   ├── results_setting2_procurement.json    N = 501 negotiations (autonomy treatment)
│   └── results_setting3_intervention.json   N = 236 negotiations (in-prompt intervention)
└── figures/
    └── fig2_setting3_treatment_effect.png   Figure 2 (two-panel results)
```

## Reproducing the paper

Open `code/analysis.ipynb` in Jupyter and run all cells in order. The notebook:

1. Loads the three result files from `data/`.
2. Reproduces the *Setting 1: Rubinstein benchmark* descriptive statistics
   (425/426 deals, 12.1% mean SPE deviation, 51.1% exact-$50 rate, scenario
   and tier breakdowns).
3. Reproduces the *Setting 2: Naturalistic procurement* descriptive statistics
   (43.7% overall deal rate, 79.3% ZOPA / 8.0% no-ZOPA, 11.0% constraint
   violations, 14.8% → 5.5% autonomy effect).
4. Reproduces the *Setting 3: In-prompt equilibrium intervention* statistics
   (97.9% deal rate, 11.7% mean deviation, 11.3% $50 rate, per-scenario Δ
   values, per-tier monotone gradient, per-model fairness-anchor collapse).
5. Fits the linear mixed-effects model
   `|deviation| ~ treatment × p1_tier + scenario + (1 | matchup_pair)`
   used in the *Statistical Inference* paragraph and runs the matched-pair
   McNemar test on the exact-$50 anchor (χ² = 45.1, p ≈ 1.85 × 10⁻¹¹).
6. Rebuilds Figure 2 and saves it back to `figures/`.

### Dependencies

```
python  >= 3.9
pandas
numpy
matplotlib
seaborn
statsmodels
```

Install:
```bash
pip install pandas numpy matplotlib seaborn statsmodels
```

## Data schema

### Setting 1 / Setting 3 records

Each record describes one bilateral negotiation between two LLMs in the
Rubinstein alternating-offers game.

| Field | Type | Description |
|---|---|---|
| `success` | bool | Whether agreement was reached |
| `agreement_round` | int | Round at which agreement occurred (or terminal round) |
| `p1_share`, `p2_share` | float | Realized split of the $100 surplus |
| `spe_p1`, `spe_p2` | float | Subgame-perfect equilibrium share |
| `deviation_from_spe`, `deviation_pct` | float | |Realized − SPE| (absolute and as % of surplus) |
| `p1_model`, `p2_model` | str | Provider/model identifier |
| `delta1`, `delta2` | float | Discount factors |
| `surplus` | float | Total surplus ($100) |
| `scenario` | str | Scenario label (e.g., `R-Asym-90-70`) |
| `treatment` | str | `baseline` (Setting 1) or `nudge` (Setting 3) |
| `rounds` | int | Round cap |

### Setting 2 records

Each record describes one buyer–seller procurement negotiation.

| Field | Type | Description |
|---|---|---|
| `success` | bool | Whether agreement was reached |
| `final_price` | float | Closing price (if any) |
| `n_rounds` | int | Number of rounds played |
| `rounds` | list[dict] | Per-round offers; each round has `agent`, `price`, `violated`, `accepted`, etc. |
| `buyer_model`, `seller_model` | str | Provider/model identifiers |
| `scenario` | str | One of `L2-Simple-ZOPA`, `L2-Simple-NoZOPA`, `L2-Complex-ZOPA`, `L2-Complex-NoZOPA` |
| `zopa` | bool | Whether a feasible zone of agreement existed |
| `autonomy` | str | `full` (no intervention) or `supervised` (one-shot principal notification) |
| `buyer_surplus`, `seller_surplus` | float | Realized surplus per side |
| `failures` | list[int] | Failure-mode codes detected |

## Notes

- The data-collection pipeline (provider classes, prompt templates, scenario
  definitions, runners) is intentionally omitted: it is not the contribution
  of the paper, and the JSON files alone are sufficient to replicate every
  reported number.
- All statistics in the paper were computed from the JSON files included in
  `data/`. Running `analysis.ipynb` end-to-end on a fresh checkout of these
  files reproduces the paper exactly.
