# ECG Signal Quality Classification for Dry-Electrode Thigh ECG

Automatic classification of ECG segment quality (**good vs. poor**) recorded with polymeric dry electrodes on the thighs, a setup intended for unobtrusive monitoring (e.g. an instrumented toilet seat).

This is the **revised version (v2)** of the analysis. Earlier results are kept in the git history.

## Overview

| | |
|---|---|
| **Data** | PhysioNet TOLIET dataset: single-lead thigh-based ECG with polymeric dry electrodes (4 channels, 1000 Hz) |
| **Signal processing** | Butterworth band-pass (0.5–40 Hz) and 50 Hz notch filtering, R-peak detection, SNR estimation, 2 s windows with 1 s step, feature extraction |
| **Labelling** | Saturated segment (>50% of samples at ADC limits) → poor; otherwise SNR ≥ 3 dB → good, SNR < 3 dB → poor |
| **Models** | Logistic Regression, Random Forest, SVM (RBF), XGBoost, 1D-CNN on raw segments |
| **Evaluation** | 5-fold `StratifiedGroupKFold` grouped by participant (no participant in both train and test), identical folds for all models, per-fold class weights, fixed seeds, mean ± std over folds |

## Changes in v2

1. Cross-validation is grouped by **participant** (86 participants, derived from the `ID` field: `12`, `12_1`, `63_2` → participant `12`, `12`, `63`).
2. All models (LR, RF, SVM, XGBoost, 1D-CNN) use the same segment set and the same 5 folds.
3. The saturation flag is no longer used as an input feature, since it determines the label. An ablation without R-peak / RR features is added.
4. Class weights (`class_weight`, `scale_pos_weight`) are computed from each fold's training data only.
5. CNN early-stopping validation uses 20% of the training-fold participants.
6. Seeds are fixed; results are reported as mean ± std over folds, with per-fold tables and a pooled confusion matrix.
7. Dataset statistics (segment and class counts, per-channel SNR and saturation rates) are reported and saved as CSV.

## Dataset statistics

- Segments: 20,937 (good 2,065 / 9.9%, poor 18,872 / 90.1%)
- Poor due to saturation: 17,207; poor due to SNR < 3 dB: 1,665
- Recordings with segments: 132; participants with segments: 85

## Results (5-fold participant-grouped CV, mean ± std)

| Features | Model | Accuracy | Recall (good) | Specificity | F1 (good) | Balanced accuracy |
|---|---|---|---|---|---|---|
| 16 features + channel | Logistic Regression | 0.911 ± 0.037 | 0.978 ± 0.018 | 0.904 ± 0.041 | 0.690 ± 0.104 | 0.941 ± 0.021 |
| 16 features + channel | Random Forest | 0.931 ± 0.032 | 0.788 ± 0.033 | 0.947 ± 0.035 | 0.698 ± 0.120 | 0.867 ± 0.031 |
| 16 features + channel | SVM (RBF) | 0.911 ± 0.040 | 0.989 ± 0.004 | 0.903 ± 0.044 | 0.694 ± 0.114 | 0.946 ± 0.020 |
| 16 features + channel | XGBoost | 0.926 ± 0.036 | 0.925 ± 0.030 | 0.926 ± 0.038 | 0.716 ± 0.119 | 0.926 ± 0.030 |
| raw waveform | 1D-CNN | 0.909 ± 0.042 | 0.952 ± 0.025 | 0.904 ± 0.045 | 0.680 ± 0.110 | 0.928 ± 0.031 |

Ablation without R-peak / RR features (10 features + channel): balanced accuracy 0.914 (LR), 0.846 (RF), 0.936 (SVM), 0.915 (XGBoost).

Because good-quality segments are rare, balanced accuracy and recall for the good class are more meaningful than plain accuracy. Full tables are in [`results_v2/`](results_v2/) (`summary_mean_std.csv`, `fold_results.csv`, `fold_info.csv`, `channel_stats.csv`, `model_comparison.png`).

![Model comparison](results_v2/model_comparison.png)

## How to run

Download the TOLIET dataset from PhysioNet.

- **Google Colab:** place the dataset zip in Google Drive (`MyDrive/`) and run the notebook; it mounts Drive and extracts the data.
- **Elsewhere:** set `TOLIET_DATA_ROOT` to the extracted dataset folder and, optionally, `TOLIET_OUT_DIR` for the result files.

```
pip install -r requirements.txt
```

The notebook comments are in Turkish.
