# Fraud Detection with PySpark

This project builds a fraud classification workflow with PySpark and Random Forest.
The notebook is written as a step-by-step portfolio project for learning and review.

## Project goal

Detect potentially fraudulent transactions while keeping the original class imbalance visible during evaluation.

## Dataset

The project uses the public PaySim synthetic financial transaction dataset. It is not real customer data from a company.

Dataset source: [PaySim synthetic financial dataset](https://www.kaggle.com/datasets/bannourchaker/frauddetection)

The raw CSV is intentionally excluded from Git because it is approximately 479 MB. Place it at:

```text
data/transactions_train.csv
```

## Approach

The notebook uses one clear pipeline:

```text
StringIndexer -> OneHotEncoder -> VectorAssembler -> PCA -> Random Forest
```

Class weights are calculated from the training split only. PCA is used to reduce the assembled feature space to five components before training the Random Forest.

## Results

The notebook was executed on 6,351,193 transactions.

| Metric | Result |
| --- | ---: |
| Fraud rate | 0.1215% |
| ROC-AUC | 0.9945 |
| PR-AUC | 0.6711 |
| Fraud precision | 0.0274 |
| Fraud recall | 0.9689 |
| Fraud F1 | 0.0532 |
| Weighted F1 | 0.9781 |

The model detects most fraudulent transactions, but the low fraud precision means that many predicted alerts are false positives. This trade-off would need to be considered before using the model for transaction review.

Confusion matrix on the test set:

| | Predicted normal | Predicted fraud |
| --- | ---: | ---: |
| Actual normal | 1,825,457 | 77,470 |
| Actual fraud | 70 | 2,180 |

## How to run

1. Use Python 3.12 and Java 17 or a compatible JDK.
2. Install the packages:

   ```bash
   pip install -r requirements.txt
   ```

3. Put `transactions_train.csv` in the `data/` folder.
4. Open and run `notebooks/fraud_detection.ipynb` from the project root.

## Project structure

```text
.
├── data/
│   ├── README.md
│   └── transactions_train.csv   # local only, not committed
├── notebooks/
│   └── fraud_detection.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

## Limitations

- PaySim is synthetic data, not live company data.
- PCA component importance is not direct importance for the original transaction columns.
- Model probability and the operational alert threshold are separate decisions.
- A production system would need threshold tuning, review-cost analysis, monitoring, and drift checks.
