# ML Learning Journal
 
I use this repo to practise machine learning as I learn it. Each level covers one concept, with a small exercise, a notebook and a short explanation in my own words. The later levels get into deploying a model as an API.
 
## How it works
 
Every level follows the same loop:
 
1. Learn the concept
2. Build one small exercise
3. Save it as a notebook in this repo
4. Write a few sentences explaining it in my own words
 
Most notebooks use the same dataset (the UCI Credit Card Default data: 30,000 clients, 23 features, about 22% defaults), so it's easy to see how the results change as the methods change.
 
## Levels
 
| Level | Topic | Notebook | Status |
|---|---|---|---|
| 1 | Foundations: features, labels, train/test split, overfitting | `01_overfitting.ipynb` | In progress |
| 2 | Classification and metrics: kNN, decision trees, precision, recall, F1, AUC | `02_classification_metrics.ipynb` | Planned |
| 3 | Regression: linear regression, gradient descent, regularisation, logistic regression | `03_regression.ipynb` | Planned |
| 4 | Real-world data: pipelines, data leakage, cross-validation, class imbalance | `04_pipeline_cv.ipynb` | Planned |
| 4+ | Shipping a model: API, Docker, experiment tracking | `ship-credit-api/` | Planned |
| 5 | Ensembles: random forest, gradient boosting | `05_ensembles.ipynb` | Planned |
| 6 | Neural networks: backpropagation, MLP | `06_neural_networks.ipynb` | Planned |
| 7 | Advanced topics: threshold tuning, explainability, fairness | `07_threshold_shap.ipynb` | Planned |
 
I'll link each notebook here as I finish it.
 
## Running the notebooks
 
You need Python 3 and Jupyter. A typical setup:
 
```bash
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy scikit-learn matplotlib jupyter
jupyter notebook
```
 
Download the UCI Credit Card Default dataset and put the CSV in a `data/` folder before running the notebooks.
 
## A note
 
These are learning notebooks, not production code. Some early ones will have mistakes that I fix later, and I'd rather leave that visible than hide it.
 
