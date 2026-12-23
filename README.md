# Student Performance Analysis & Prediction

End-to-end EDA and regression workflow on `StudentPerformanceFactors.csv` (6,607 rows, 20 columns, 0 duplicates) to predict `Exam_Score`.

## Dataset & Cleaning Notes
- **Missing values:** Handled inside a leakage-safe `ColumnTransformer` + `Pipeline` (`median` for numeric, `most_frequent` for categoricals) across `Parental_Education_Level` (90), `Teacher_Quality` (78), and `Distance_from_Home` (67).
- **Outlier check:** Flagged 1 row (`index 1525`) with `Exam_Score = 101` above the usual 100 ceiling.
- **Key drivers:** `Attendance` (r = 0.58) and `Hours_Studied` (r = 0.45) show the strongest linear correlation with `Exam_Score`.

## Model Comparison (80/20 Split)
| Model | MAE | RMSE | R² |
| :--- | :---: | :---: | :---: |
| LinearRegression | 0.446 | 1.800 | 0.7707 |
| Ridge | 0.446 | 1.800 | 0.7707 |
| RandomForest | 1.069 | 2.153 | 0.6720 |

Linear and Ridge outperformed Random Forest here, pointing to a mostly additive score relationship; a few high-score anomalies pull RMSE above MAE.

## Repository Structure
- `data/StudentPerformanceFactors.csv` & `data/students_cleaned.csv`
- `output/01_exam_score_dist.png`
- `output/02_corr_heatmap.png`
- `output/03_attendance_vs_score.png`
- `output/04_model_comparison.png`
- `task2_student_performance.ipynb`

