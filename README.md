# Classic Machine Learning Models

Hands-on notebooks applying the core supervised and unsupervised algorithms to public datasets, each with preprocessing, training and evaluation.

**Tools:** Python · scikit-learn · pandas · NumPy · Matplotlib / Seaborn

| Notebook | Algorithm | Dataset | Task | Result |
|---|---|---|---|---|
| [`decisiontree.ipynb`](notebooks/decisiontree.ipynb) | Decision Tree | Car Evaluation (UCI) | Classify car acceptability | 95.7% accuracy |
| [`knn.ipynb`](notebooks/knn.ipynb) | K-Nearest Neighbours | Adult Income (UCI) | Predict income > $50K | 81.1% accuracy |
| [`naive.ipynb`](notebooks/naive.ipynb) | Naive Bayes | Adult Income (UCI) | Predict income > $50K | 79.1% accuracy |
| [`svm.ipynb`](notebooks/svm.ipynb) | Support Vector Machine | Hepatitis (UCI) | Predict patient outcome | 71.0% accuracy |
| [`kmean.ipynb`](notebooks/kmean.ipynb) | K-Means | Mall Customers | Customer segmentation | Clusters by income & spending |
| [`preprocessing.ipynb`](notebooks/preprocessing.ipynb) | Preprocessing pipeline | NSL-KDD (network intrusion) | Feature selection, scaling, encoding, imbalance handling | — |

## Run it

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
jupyter notebook notebooks/
```

All datasets are in [`data/`](data/); notebooks read them with relative paths.
