# ML-Capstone-Project

A machine learning project on the **Medical Cost Personal dataset** (`insurance.csv`, from Kaggle). The project covers three tasks:

| Task | Model | Target | Metrics |
|------|-------|--------|---------|
| Regression | Linear Regression | `charges` | MSE, RMSE, R2 |
| Classification | Logistic Regression | `smoker` | Accuracy, Confusion Matrix, Precision, Recall |
| Clustering | K-Means | none | Elbow method, Silhouette Score |

## Dataset
- 1338 rows and 7 columns: `age`, `sex`, `bmi`, `children`, `smoker`, `region`, `charges`.
- No missing values, and 1 duplicated row (removed during cleaning).

## Project structure
```
ML-Capstone-Project/
├── data/            # insurance.csv
├── notebooks/       # ml_capstone_final.ipynb
├── results/         # saved plots
├── README.md
└── project_report.pdf
```

## How to run
1. Clone the repository:
   ```
   git clone <repo-link>
   cd ML-Capstone-Project
   ```
2. Create and activate a virtual environment:
   ```
   python -m venv venv
   venv\Scripts\activate          # on Mac/Linux: source venv/bin/activate
   ```
3. Install the libraries:
   ```
   pip install pandas numpy scikit-learn matplotlib seaborn jupyter
   ```
4. Start Jupyter and open `notebooks/ml_capstone_final.ipynb`:
   ```
   jupyter notebook
   ```
5. In the first loading cell, change the path to `../data/insurance.csv`, then run all the cells in order. The plots are saved in the `results/` folder.

You can also run the notebook on Google Colab: https://colab.research.google.com/drive/1XqIZE2D89d61yFHnhWYLqgBbjGIyD4-6?usp=sharing
(upload `insurance.csv` to the Colab files first).

## Steps in the notebook
1. Load the data and inspect the size and data types.
2. EDA: target distribution, class balance, correlations, box plots.
3. Cleaning: missing values, duplicates, One-Hot Encoding.
4. Scaling (StandardScaler) and 80/20 train-test split.
5. Linear Regression, Logistic Regression and K-Means with their evaluation.

## Report
The full report is in [project_report.pdf](project_report.pdf).
