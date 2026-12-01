
# Breast Cancer Diagnosis Prediction

Predicts whether a tumour is malignant or benign from 30 cell-nucleus measurements. Educational project, not for medical use.

**Dataset:** Wisconsin Diagnostic Breast Cancer (569 samples, 30 features, no missing values)
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## What I did
1. Inspected the data (357 benign, 212 malignant, no missing values).
2. EDA: class balance, box plots, correlation heatmap.
3. Split 80/20 (stratified), scaled features, trained 3 models and compared with 5-fold cross-validation.
4. Evaluated with accuracy, precision, recall, F1 and a confusion matrix.

## Results
| Model | Test Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | 0.982 | 0.986 | 0.986 | 0.986 |
| KNN | 0.956 | 0.959 | 0.972 | 0.966 |
| Random Forest | 0.956 | 0.959 | 0.972 | 0.966 |

## Key findings
- Logistic Regression performed best (98.2% test accuracy).
- Worst perimeter, worst area and worst concave points were the top Random Forest features.

## How to run
Open `Breast_Cancer_Prediction (1).ipynb` in Google Colab and click Runtime → Run all.
