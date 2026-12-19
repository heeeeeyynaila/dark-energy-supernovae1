# The Expanding Universe: Dark Energy from Type Ia Supernovae

Cosmological parameter estimation with 5,000 simulated **Type Ia supernovae**. The notebook fits cosmological models to the distance modulus versus redshift relation, measures the matter density **Ω<sub>m</sub>** with three independent uncertainty methods, tests whether the expansion of the Universe is accelerating, and compares competing models. Built in 3 days for Challenge I of the **TWISB 3.0** national astronomy and mathematics hackathon (Higher School of Mathematics, Algeria, 10–12 December 2026).

## The science in short

Every supernova provides a redshift *z* and a distance modulus *μ*. Each cosmological model predicts *μ(z)*, so fitting the models to the data constrains how the Universe expands. In a flat ΛCDM universe the deceleration parameter is `q0 = 1.5 Ωm − 1`, and the expansion accelerates when `q0 < 0` (that is, `Ωm < 2/3`).

## What the notebook does

| Step | Content |
|---|---|
| Data check | Real ranges, missing values, duplicates and impossible errors. Mismatches between the official description and the file are reported. |
| Fast distance function | One integration along a fine redshift grid (20,001 points, `cumulative_trapezoid`) instead of thousands of `quad` calls. |
| Unit tests | The distance machinery is checked against exact results in a PASS/FAIL table, and the notebook stops if any test fails. |
| ΛCDM fit | Inverse-variance-weighted χ² on a grid of 2,001 values of Ω<sub>m</sub>, refined with a bounded minimiser. |
| Uncertainty on Ω<sub>m</sub> | (a) profile likelihood (Δχ² = 1 and 4), (b) bootstrap with 1,000 resamples, (c) MCMC (emcee if installed, otherwise a built-in NumPy Metropolis–Hastings sampler). |
| Mock recovery test | 200 simulated datasets with known Ω<sub>m</sub> = 0.30 check that the pulls and coverage are honest. |
| Acceleration | q<sub>0</sub> from the ΛCDM fit, its significance, and a model-independent cosmography cross-check using z < 0.3 only. |
| Model comparison | ΛCDM, Einstein–de Sitter, a linear Hubble law and wCDM, compared with χ², AIC and BIC. |
| Robustness | Outlier removal, low/high-redshift and low/high-error splits, a cut on peculiar velocities (z < 0.02), the H<sub>0</sub>–magnitude degeneracy, and per-bin contributions to Δχ². |
| wCDM extension | A dark-energy equation of state *w* as a free parameter, with confidence contours. |

All random numbers use seed 42, and every number reported is computed in the run from the CSV.

## Outputs

Running the notebook writes, among others:

- `model_comparison.csv`, `binned_residuals.csv`, `robustness.csv`, `eds_vs_lcdm_per_bin.csv`
- Figures: Hubble diagram with residuals, binned residuals, residual normality and Q-Q plot, the breakdown of the linear Hubble law, EdS versus ΛCDM per redshift bin, and wCDM contours.

The final results table (Ω<sub>m</sub> with its uncertainties, q<sub>0</sub> and the model comparison) is in the notebook's results section.

## Repository structure

```
dark-energy-supernovae/
├── dark_energy_supernovae.ipynb   # the full notebook (rename your file to this)
├── README.md
├── requirements.txt
├── data/
│   └── challenge1_supernovae.csv  # not included: see "Data" below
└── outputs/                       # tables and figures written by the notebook
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook dark_energy_supernovae.ipynb
```

The notebook finds the CSV automatically under `/kaggle/input`, with a fallback to a local `data/` folder. On Kaggle, add the competition dataset as an input first and run all cells.

**Requirements:** `numpy`, `scipy`, `pandas`, `matplotlib`, `jupyter`. Optional: `emcee` (without it the built-in sampler is used).

## Data

The supernova catalogue belongs to the hackathon organisers and is not redistributed here. Place `challenge1_supernovae.csv` in `data/`.

## Notes on the method

- Supernova magnitudes alone cannot measure H<sub>0</sub>, because it is degenerate with the absolute magnitude. They constrain only the shape of *μ(z)*, and hence Ω<sub>m</sub>.
- Einstein–de Sitter sits on the boundary of the allowed Ω<sub>m</sub> range, so its rejection uses the appropriate boundary statistics (a ½χ²₀ + ½χ²₁ mixture) instead of an ordinary χ²₁ test.

## Author

Built by **Amoria Naila** (team leader and data analyst) and teammates at the TWISB 3.0 hackathon, December 2026.

## License

MIT (suggested). Add a `LICENSE` file if you choose this.
