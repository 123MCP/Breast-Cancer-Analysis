# Breast Cancer Tumor Feature Analysis

An exploratory Python analysis of the [Breast Cancer Wisconsin (Diagnostic) dataset](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data) (569 fine-needle aspirate samples: 357 benign, 212 malignant) examining which cell nucleus measurements most strongly distinguish malignant from benign tumors.

## Data Cleaning
- Loaded the raw Kaggle CSV in `pandas` and identified an empty 33rd column (`Unnamed: 32`) caused by a trailing comma in the header row.
- Dropped the empty column (`569 × 32`) and excluded the non-predictive `id` column before computing correlations.

## Key Findings
- **Benign vs. Malignant Breakdown:** 62.7% benign (`357`) and 37.3% malignant (`212`).
- **Tumor Size & Shape:** Malignant tumors showed a notably higher average radius (`[paste M radius_mean]` vs. `[paste B radius_mean]`) and concavity (`[paste M concavity_mean]` vs. `[paste B concavity_mean]`).
- **Strongest Predictors:** The "worst" (largest) measurements—such as `concave points_worst`, `perimeter_worst`, and `radius_worst`—had the highest Pearson correlations with malignancy.

### Benign vs. Malignant Feature Distributions
<img src="https://raw.githubusercontent.com/123MCP/Breast-Cancer-Analysis/main/tumor_features_comparison.png" width="700">

### Top 10 Features Correlated with Malignancy
<img src="https://raw.githubusercontent.com/123MCP/Breast-Cancer-Analysis/main/top_malignancy_predictors.png" width="700">

## Limitations & Next Steps
- This dataset measures cell-nucleus geometry from biopsy images rather than genomic or survival outcomes, and Pearson correlation only captures linear relationships.
- Next, I plan to explore clinical and survival datasets (such as METABRIC) and build a simple classification model.

## Code
Full analysis and plotting code: [BreastCancer.ipynb](BreastCancer.ipynb)
