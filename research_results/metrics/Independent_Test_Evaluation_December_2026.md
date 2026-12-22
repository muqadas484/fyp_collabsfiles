# Independent Test Evaluation — December 2026

## Test prediction data

- Shape: **118,800 rows × 5 columns**
- Columns: `Target`, `Model`, `Actual`, `Predicted`, `Residual`
- Saved source file in Google Drive:
  `/content/drive/MyDrive/FYP_NEW_FULL_BENCHMARK/FINAL_ML_RESULTS/INDEPENDENT_EVALUATION/INDEPENDENT_TEST_METRICS.csv`

### Preview

| Target | Model | Actual | Predicted | Residual |
|---|---|---:|---:|---:|
| Encryption_Time_ms | Random_Forest | 7.557842 | 7.700208 | -0.142366 |
| Encryption_Time_ms | Random_Forest | 6.675312 | 7.700208 | -1.024896 |
| Encryption_Time_ms | Random_Forest | 6.785994 | 7.700208 | -0.914214 |
| Encryption_Time_ms | Random_Forest | 6.670176 | 7.720932 | -1.050756 |
| Encryption_Time_ms | Random_Forest | 6.662503 | 7.720932 | -1.058429 |

Detected columns:
- Target: `Target`
- Model: `Model`
- Actual: `Actual`
- Predicted: `Predicted`

## Final test metrics

| Target | Model | Test Samples | R² | R² (%) | MAE (ms) | RMSE (ms) |
|---|---|---:|---:|---:|---:|---:|
| Computation_Time_ms | Random_Forest | 19,800 | 0.88580 | 88.58046 | 2.16856 | 3.76595 |
| Computation_Time_ms | XGBoost | 19,800 | 0.88530 | 88.52990 | 2.16464 | 3.77427 |
| Encryption_Time_ms | Random_Forest | 19,800 | 0.79498 | 79.49756 | 5.15725 | 7.14820 |
| Encryption_Time_ms | XGBoost | 19,800 | 0.80068 | 80.06819 | 5.03483 | 7.04802 |
| Total_Execution_Time_ms | Random_Forest | 19,800 | 0.80968 | 80.96802 | 7.16374 | 9.98840 |
| Total_Execution_Time_ms | XGBoost | 19,800 | 0.81199 | 81.19905 | 7.07579 | 9.92759 |

## Best model per target

| Target | Best Model | Test R² | R² (%) | MAE (ms) | RMSE (ms) |
|---|---|---:|---:|---:|---:|
| Computation_Time_ms | Random_Forest | 0.88580 | 88.58% | 2.16856 | 3.76595 |
| Encryption_Time_ms | XGBoost | 0.80068 | 80.07% | 5.03483 | 7.04802 |
| Total_Execution_Time_ms | XGBoost | 0.81199 | 81.20% | 7.07579 | 9.92759 |

## Evaluation status

**EVALUATION COMPLETED SUCCESSFULLY.**

The test prediction dataset contains 118,800 prediction records, while each target/model metric is calculated over 19,800 test samples.

## Interpretation note

R² is the coefficient of determination and is reported here as a percentage by multiplying it by 100. MAE and RMSE are reported in milliseconds. Total execution time is a separately evaluated prediction target in this result set.

---
