# LF_Perovskite: leakage-aware stacked ensembles for lead-free perovskite band gaps

This repository contains the MATLAB code for the paper:

> P.D. Raval, R. Parmar, *Leakage-Aware Stacked Ensembles with Engineered Descriptors for Accurate Band-Gap Prediction of Lead-Free ABX<sub>3</sub> and Double Perovskites*, Computational Materials Science (submitted, 2026).

A full citation will be added here once the paper is published.

The code predicts the band gaps of 1016 lead-free ABX<sub>3</sub> and A<sub>2</sub>B′B″X<sub>6</sub> perovskites with a stacked ensemble. The ensemble combines random forest, LSBoost, SVR, a bagged neural network and an ARD Gaussian process. It is evaluated with cross-validation grouped by formula and by composition cluster, so that no formula (or near-duplicate chemistry) appears in both the training and test folds.

## What the script does

`LF_Perovskite_V3_Improved.m` tests five modelling stages (A–E) on identical folds:

| Stage | Change |
|---|---|
| A | Baseline stack (RF, LSBoost, SVR, NN), with weights from formula-grouped out-of-fold predictions |
| B | + Label consolidation: repeated formulas with conflicting band gaps are replaced by their mean in the **training folds only** |
| C | + Engineered features: electronegativity difference, ionisation-energy sums and ratios, halide fractions and mixing entropy, B-site × halide interactions, organic-cation count and element count |
| D | + ARD Matérn-5/2 Gaussian process and a bagged neural network |
| E | + Stack weights learned from composition-cluster-grouped out-of-fold predictions |

It also computes:
- three-class classification metrics: narrow < 1.1 eV, PV window 1.1–1.7 eV, wide ≥ 1.7 eV;
- training and prediction timing;
- leave-one-element-out (LOEO) transfer;
- learning curves;
- Gaussian-process uncertainty (σ) diagnostics.

## Requirements

- MATLAB R2023a or later
- Statistics and Machine Learning Toolbox (required)
- Parallel Computing Toolbox (optional; used for `parfor` when `cfg.useParallel = true`)

## Data

The script reads the 1016-compound dataset released with the base study:

- R. Moeinimajd, M. Samadpour, *A unified machine learning framework for band gap prediction in lead-free ABX₃ and double perovskites*, Mater. Today Commun. 54 (2026) 115574. https://doi.org/10.1016/j.mtcomm.2026.115574
- Dataset: https://github.com/samadpour/Lead-Free-Band-Gap (commit 7f32ba9)

Place the CSV in the MATLAB Current Folder. The script looks for either of these file names:

```
LF_final_ABX3A2BbX6.csv
LF_final_ABX3+A2BbX6.csv
```

It expects these columns: `band_gap` (target), `pretty_formula`, `structure-type` (0 = ABX₃, 1 = double perovskite), and the 55 numeric predictors of the base study. Those predictors are ten B- and X-site electronic and mass descriptors, 44 element counts and the structure index.

The script drops only rows with a missing band gap, formula or structure index, or with no numeric predictors at all. No row of the 1016-row dataset meets that condition, so all entries are used.

## How to run

1. Put `LF_Perovskite_V3_Improved.m` and the CSV in the same folder, and make it the MATLAB Current Folder.
2. **Quick smoke test (a few minutes).** In section 0 (configuration), set:
   ```matlab
   cfg.quick = true;
   ```
   This uses smaller models, 1 repeat and at most 4 LOEO elements.
3. **Full run.** Set `cfg.quick = false` and run the script.

### Reproducing the reported results

The paper reports a **single run** of 5-fold grouped cross-validation with seed 2028. Before the full run, set:

```matlab
cfg.nRepeats = 1;   % the paper's results are from one repeat
cfg.seed     = 2028;
```

Other settings used in the paper (these are the script defaults):

| Setting | Value |
|---|---|
| Outer folds `cfg.K` | 5 |
| Inner (stacking) folds `cfg.innerK` | 5 |
| Composition clusters `cfg.nClusters` | 40 (k-means, 5 replicates) |
| RF / LSBoost trees | 300 / 300 |
| Neural-network iterations; bagged networks in stage D | 300; 3 |
| Class edges | 1.1 and 1.7 eV |

The model hyperparameters are listed in Table 1 of the paper.

## Outputs

All outputs are written to `LF_V3_Improved_Results/`.

**Tables (CSV, some also as LaTeX `.tex`)**
- `Table_A_Ladder`: RMSE, R² and RMSE on unique formulas for stages A–E, with the paired gain and corrected p-value (Nadeau–Bengio) for each stage
- `Table_B_Models_Classification`: regression and classification metrics for each model
- `Table_C_PerClass`: precision, recall and F1 for each band-gap class
- `Table_D_Timing`: training and prediction times
- `Table_E_LOEO_PerElement`, `Table_E_LOEO_Summary`: leave-one-element-out transfer
- `Table_F_LearningCurve`: learning curve
- `All_Metrics.csv`: all metrics, for all schemes and models
- `Predictions_RowLevel.csv`: out-of-fold predictions (baseline and final stack) and GP σ for every compound

**Figures (PNG at 600 dpi, and vector PDF)**
`Fig1_Ladder`, `Fig2_Parity`, `Fig3_ErrorCDF`, `Fig4_ConfusionMatrices`, `Fig5_ClassificationMetrics`, `Fig6_AccuracyVsCost`, `Fig7_Timing`, `Fig8_ErrorBreakdown`, `Fig9_StackWeights`, `Fig10_LOEO`, `Fig11_LearningCurve`, `Fig12_Uncertainty`

The script's figure numbers are not the same as the figure numbers in the paper.

**Workspace**
- `V3_Improved_Results.mat`: configuration, predictions, fold assignments and all results (MATLAB v7.3)

## Citation

If you use this code, please cite the paper above and the base study (Moeinimajd & Samadpour, 2026) that provides the dataset.

```
@article{Raval2026LFPerovskite,
  author  = {Raval, Pranav D. and Parmar, Rakesh},
  title   = {Leakage-Aware Stacked Ensembles with Engineered Descriptors for Accurate
             Band-Gap Prediction of Lead-Free {ABX3} and Double Perovskites},
  journal = {Computational Materials Science},
  year    = {2026},
  note    = {Submitted}
}
```

## Licence

[LICENCE PLACEHOLDER: for example, MIT. Add a `LICENSE` file to the repository.]

## Contact

Pranav D. Raval, Department of Electrical Engineering, L.E. College, Morbi, Gujarat, India. pranavraval13@yahoo.co.in
