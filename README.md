# Breast Cancer Tumor Feature Analysis (Wisconsin Diagnostic Dataset)

## Abstract

**Background:** Distinguishing benign from malignant breast masses early relies heavily on how abnormal tumor cell nuclei appear under microscopy. This project explores the [Breast Cancer Wisconsin (Diagnostic) dataset](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data) (569 fine-needle aspirate biopsy samples: 357 benign, 212 malignant) to identify which cell-nucleus measurements separate malignant from benign tumors most clearly.

**Methods:** After cleaning the raw Kaggle CSV in Python (`pandas`), I compared summary statistics and distributions of key size and shape features across benign (`B`) and malignant (`M`) samples using side-by-side boxplots. I then encoded diagnosis as binary (`M = 1`, `B = 0`) and calculated Pearson correlations across all 30 numeric cell-nucleus features to rank the strongest individual predictors of malignancy.

**Results:** Malignant tumors were substantially larger and more irregular in shape than benign tumors, with higher mean radius (`[paste M radius_mean]` vs. `[paste B radius_mean]`) and mean concavity (`[paste M concavity_mean]` vs. `[paste B concavity_mean]`). Across all 30 measurements, the "worst" (largest/most extreme) features—especially `concave points_worst`, `perimeter_worst`, and `radius_worst`—had the strongest correlations with a malignant diagnosis.

**Takeaway:** Extreme ("worst") cell-nucleus size and boundary-irregularity measurements separate malignant from benign biopsies far more sharply than average texture or symmetry features alone.

## 1. Methods

- **Data cleaning:** Loading the raw Kaggle CSV revealed an empty 33rd column (`Unnamed: 32`) caused by a trailing comma in the header row. I dropped that empty column (leaving `569 × 32`) and removed the non-predictive patient `id` column before running correlations.
- **Feature comparison:** I grouped the 569 samples by `diagnosis` (62.7% benign, 37.3% malignant) and plotted boxplots comparing tumor size (`radius_mean`) and contour irregularity (`concavity_mean`).
- **Correlation ranking:** I converted `diagnosis` to numeric (`1 = Malignant`, `0 = Benign`), calculated Pearson correlations for all 30 features, and plotted the top 10 predictors.

## 2. Results

### 2.1 Benign vs. Malignant Feature Distributions

Malignant samples showed consistently higher tumor radius (`[paste M radius_mean]` vs. `[paste B radius_mean]`) and concavity (`[paste M concavity_mean]` vs. `[paste B concavity_mean]`), with noticeably wider spread among malignant tumors.

<img src="https://raw.githubusercontent.com/123MCP/Breast-Cancer-Analysis/main/tumor_features_comparison.png" width="700">

### 2.2 Top 10 Features Correlated with Malignancy

The strongest single predictors of malignancy were overwhelmingly the "worst" (largest) contour and size measurements (`concave points_worst`, `perimeter_worst`, `radius_worst`, and `area_worst`).

<img src="https://raw.githubusercontent.com/123MCP/Breast-Cancer-Analysis/main/top_malignancy_predictors.png" width="700">

## 3. Discussion & Limitations

- **Scope of the data:** This dataset only captures cell-nucleus geometry from biopsy images—it doesn't include molecular subtypes, gene mutations, or long-term patient survival.
- **Linear correlations only:** Pearson correlation measures linear relationships one feature at a time and doesn't capture combinations of features or nonlinear boundaries.
- **Follow-up project:** To go deeper into clinical outcomes and genomics, I built a larger survival, mutation, and machine learning study on the 1,904-patient METABRIC cohort here: [METABRIC Breast Cancer Analysis](https://github.com/123MCP/Breast-Cancer-Data-Analysis-METABRIC-).

## 4. Code & Tools

- **Notebook:** [BreastCancer.ipynb](BreastCancer.ipynb)
- **Dataset:** [Breast Cancer Wisconsin (Diagnostic) Data Set (Kaggle / UCI)](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data)
- **Libraries:** `pandas`, `matplotlib`, `seaborn`
