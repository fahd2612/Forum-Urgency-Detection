# Online Learning Forum Urgency Detection

A university team project in Data Analytics and Optimization exploring how natural language processing and machine learning can identify urgent student forum posts.

## Approach

- Cleaned and analyzed forum metadata and post text, including missing values, feature engineering, and categorical encoding.
- Compared TF-IDF, MiniLM sentence embeddings, and GloVe word embeddings.
- Evaluated statistical feature selection using correlation, chi-square, ANOVA, and mutual information.
- Compared K-Nearest Neighbors, Random Forest, Logistic Regression, and Linear SVM models, including class balancing, stratified cross-validation, and grid search.
- Explored text clusters with K-means, elbow and silhouette analysis, and PCA visualization.

The target is a binary urgency label derived from the dataset's annotated urgency score (at least 4 on a seven-point scale).

## Files and setup

- `TheFinal.ipynb`: the original analysis notebook with saved cell outputs cleared.
- `requirements.txt`: Python dependencies.

Create a virtual environment and install dependencies:

```bash
python -m pip install -r requirements.txt
jupyter notebook TheFinal.ipynb
```

The notebook expects an authorized copy of `dataset.xlsx` in the working directory. The original dataset, individual forum posts, identifiers, and notebook outputs are not included. Obtain data through the original dataset provider, subject to its access conditions. The upstream research repository is [edxclassify](https://github.com/akshayka/edxclassify).

The full notebook has not been rerun in this sanitized checkout. Some steps can use significant RAM; text embedding models may require an initial download.

## Evaluation limitations

This notebook reflects the original coursework experiments. TF-IDF and supervised metadata feature selection are fitted before the held-out train/test split, so the recorded model comparisons are exploratory. A follow-up should fit all learned preprocessing and feature selection within training folds and evaluate once on untouched test data. Holding out an entire course would additionally test transfer to new courses.
