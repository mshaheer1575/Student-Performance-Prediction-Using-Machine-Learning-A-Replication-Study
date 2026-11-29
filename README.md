# Student Performance Prediction Using Machine Learning: A Replication Study

Replication of a 2025 research paper on predicting student performance with Logistic Regression, Decision Tree, Random Forest and SVM, using the same dataset and methodology, followed by an honest comparison with the paper's reported results.

**Name:** Muhammad Shaheer

## Paper replicated

H. Golay, M. Sharan and P. Shoran, "Student Performance Prediction in Learners Centric Approach with Machine Learning," *EPJ Web of Conferences*, vol. 341, Art. 01033, 2025.
https://www.epj-conferences.org/10.1051/epjconf/202534101033

## Dataset

Students Performance Dataset (Kaggle): 2,392 students, 15 columns, target `GradeClass` (5 classes).
https://www.kaggle.com/datasets/rabieelkharoua/students-performance-dataset

The CSV file is not modified. Download it from Kaggle and place it next to the notebook (the notebook expects the name `Student_performance_data _.csv`).

## What the notebook does

1. Loads the data and checks its quality (missing values, duplicates, types, invalid targets).
2. Exploratory data analysis (distributions, correlations, class balance).
3. Pre-processing: drops `StudentID` and `GPA`, standardises `Age`, `StudyTimeWeekly` and `Absences` (scaler fitted on training data only).
4. 70:30 stratified train/test split.
5. Trains Logistic Regression, Decision Tree, Random Forest and SVM (scikit-learn defaults, since the paper gives no hyperparameters).
6. Evaluates with accuracy and weighted precision, recall and F1-score, plus confusion matrices and per-class reports.
7. Repeats the experiment with seeds 42, 21 and 7 and reports mean and standard deviation.
8. Compares the results with the paper and computes feature importance.
9. Optional extra experiment: the same models with `GPA` included.

## Main results (GPA excluded)

| Model | Paper accuracy | Our accuracy (3-seed mean ± SD) | Difference |
|---|---:|---:|---:|
| Logistic Regression | 75.16% | 72.98% ± 1.64 | −2.18 pp |
| Decision Tree | 92.48% | 61.61% ± 1.46 | −30.87 pp |
| Random Forest | 87.06% | 70.19% ± 1.69 | −16.87 pp |
| SVM | 83.51% | 71.73% ± 2.08 | −11.78 pp |

Only Logistic Regression came close to the paper. The paper's model ranking was not reproduced.

## Optional experiment: GPA included (seed 42)

| Model | Accuracy without GPA | Accuracy with GPA |
|---|---:|---:|
| Logistic Regression | 74.37% | 80.64% |
| Decision Tree | 60.17% | 85.52% |
| Random Forest | 69.92% | 91.92% |
| SVM | 72.56% | 83.70% |

`GradeClass` is derived from `GPA`, so using GPA as an input is a target-leakage risk. The GPA-excluded run is therefore the primary experiment. GPA is a likely reason for the gap to the paper, but this is a hypothesis, not a confirmed cause.

## Notes on the paper

While replicating, several issues were found in the paper (details in the report):

- Random Forest accuracy is given as both 87.06% and 88.31%.
- Class labels are described the wrong way round (in the data, class 0 is the best grade and class 4 the worst).
- Hyperparameters, random seed and the use of GPA are not stated.

## How to run

1. Download the dataset from Kaggle and put the CSV in the same folder as the notebook.
2. Open `Student_Performance_Prediction.ipynb` in Google Colab or Jupyter.
3. Run all cells from top to bottom.

**Environment used:** Python 3.13.18, scikit-learn 1.6.1, pandas 2.2.3, NumPy 2.4.6, matplotlib 3.10.0, seaborn 0.13.2.

Random seed 42 is used for the main experiment, so results are reproducible.

## Repository contents

- `Student_Performance_Prediction.ipynb`: full code, outputs and notes.
- `README.md`: this file.

## Academic integrity

All code and results come from my own notebook. The paper's authors' code was not used.
