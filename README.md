# Temporal Evaluation of Residual-Feature Models for False Data Injection Detection in Distributed Energy Resources

How reliably can a classifier flag a mismatch between two power measurements when tested on a different time interval? This study compares four feature sets across three recordings from [ELECTRON SUC1, version 1.0](https://doi.org/10.5281/zenodo.12773981).

## Run the analysis

Download [DER.ipynb](./DER.ipynb) and open it in Jupyter. The notebook includes the three original CSVs as compressed data. It verifies checksums before extracting them into `results/`. No network access is required after installation.

Use a clean Python 3.12 environment and run the following commands in the notebook directory.

```bash
python -m pip install notebook numpy==2.3.5 pandas==2.2.3 scipy==1.17.0 scikit-learn==1.8.0 matplotlib==3.10.8
python -m notebook DER.ipynb
```

Restart the kernel and run all cells in order. Generated tables and figures in `results/` are overwritten on rerun. The notebook checks the held-out counts and all 16 mean F1 scores in Table VI.

## Data and target

| Scenario | Target | Recorded rows | Scored rows | Proxy positives |
|---|---|---:|---:|---:|
| S1 | Wind power | 242 | 242 | 69 |
| S2 | Battery storage power | 206 | 206 | 82 |
| S3 | Battery storage set-point | 205 | 201 | 81 |
| **Total** | | **653** | **649** | **232** |

A positive label means that the absolute discrepancy between two aligned measurements exceeds a fitted threshold. The recordings lack independently verified attack labels for each observation. Scores therefore measure agreement with a mismatch rule. The denial-of-service scenario S4 falls outside the study.

## Revised evaluation

1. Divide each recording into four contiguous blocks. Hold out the same block number in all three recordings for each fold.
2. Estimate the lag and mismatch threshold separately for each scenario using training rows only. Freeze both before scoring the held-out block.
3. Restart first differences at each segment boundary. S3 uses a one-sample lag, so the first row of each S3 test block supplies history and receives no score.
4. Compare all feature sets on identical eligible rows. Compute F1 separately for each fold and average the four scores with equal weights.

Only Fold 4 trains exclusively on earlier observations. The other folds measure performance on an omitted interval with some later observations available for training.

## Results from the revised manuscript

Mean F1 by feature set (Table VI)

| Model | Indirect (4) | Raw (10) | Raw + residuals (15) | Full (25) |
|---|---:|---:|---:|---:|
| Random forest | 0.516 | 0.728 | 0.772 | 0.767 |
| Histogram gradient boosting | 0.638 | 0.842 | 0.822 | 0.798 |
| Logistic regression | 0.520 | 0.645 | 0.645 | 0.620 |
| Equal-weight soft voting | 0.613 | 0.846 | 0.830 | 0.801 |

The indirect set excludes the six channels used to define the proxy. The full set adds ten first differences to the 15 measurements and residuals.

The ensemble scored higher on average with raw measurements. The paired 95% moving-block bootstrap interval for the full-minus-raw F1 difference was **[−0.140, 0.030]**. It includes zero.

| Full ensemble | Scored rows | Proxy positives | F1 |
|---|---:|---:|---:|
| Fold 1 | 164 | 69 | 0.887 |
| Fold 2 | 161 | 65 | 1.000 |
| Fold 3 | 163 | 64 | 0.934 |
| Fold 4 | 161 | 34 | 0.381 |

In Fold 4 the full ensemble detected 8 of 34 proxy positives, while the raw ensemble detected 17. Independent intervention timestamps would be needed to assess detection of actual attacks.

## Output guide

| File in results/ | Contents |
|---|---|
| parameters.csv | Fitted lags, thresholds and positive counts by scenario and split |
| scores.csv | Row identifiers, proxy labels and probabilities for all models in the temporal and random-row experiments |
| groups.csv | Probabilities for randomized ten-row groups |
| metrics.csv | Fold metrics and confusion counts for the runs in scores.csv |
| mean_f1.csv | Mean temporal F1 by feature set and model |
| diagnostics.csv | Mismatch extremes and missed positives by fold and scenario |
| fig1.png, fig2.png, fig3.png | Feature comparison, ensemble scores and pooled ROC curves |

The notebook prints the perturbation checks, bootstrap intervals, swap tests and randomized group summaries. The release archive also contains these logs as `audit.txt` and `stats.txt`.

Use `local` for the primary results and `gap` for the five-row sensitivity analysis. The diagnostic modes `old`, `oldReference` and `oldRandom` deliberately use recording-wide preprocessing. The earlier temporal reconstruction scores 653 observations with ensemble F1 of 0.802. The primary result is 0.801 on 649 observations.

## Data attribution

Data are unchanged CSV files renamed S1.csv, S2.csv and S3.csv from L. Hadjidemetriou, M. Asprou, I. Ciornei, C. Charalambous and E. Tekki, Dataset SUC1/S1-S4: Cyberattack scenarios on DER energy management and control, v1.0, Zenodo, 2024. https://doi.org/10.5281/zenodo.12773981 (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). Original names and MD5 checksums follow.

- Electron_SUC1_S1_Pwind_Attack_Measurements.csv 31aa1663c50467b2a0b730f276eaa524
- Electron_SUC1_S2_Pbss_meas_Attack_Measurements.csv 919f38ab276465e37a4393d86f0480c0
- Electron_SUC1_S3_Pbss_ref_Attack_Measurements.csv d703dcbc07ce92e7e85e44474133c017

