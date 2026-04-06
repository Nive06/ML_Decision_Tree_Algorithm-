# ML_Decision_Tree_Algorithm-
Iris flower species classifier built with a Decision Tree algorithm — a hands-on project to understand how trees split data, minimize Gini impurity, and make predictions.

**Iris Flower Species Predictor — Decision Tree**
I recently learned the Decision Tree algorithm and built this project to apply it on a real dataset and understand how it works in practice.

**About**
A Decision Tree classifier that predicts the species of an Iris flower (Setosa, Versicolor, or Virginica) from 4 measurements — sepal length, sepal width, petal length, and petal width.
The dataset is built into scikit-learn, so no downloads needed.

**How the Decision Tree Works**
The algorithm learns by asking yes/no questions about your features. At each step it picks the question that best separates the classes measured by Gini impurity (0 = perfectly pure, 1 = totally mixed).
Root: petal length <= 2.45?
 ├── True  → SETOSA   (gini = 0.0, perfect!)
 └── False → ask another question...
               ├── petal length <= 4.75?
               │    ├── True  → VERSICOLOR
               │    └── False → VIRGINICA
max_depth=3 - limits the tree to 3 questions deep without it, the tree memorises training data (overfitting) and fails on new inputs.

**What I Learned**

1. How Gini impurity drives splitting decisions
2. Why max_depth prevents overfitting
3. Petal measurements matter far more than sepal measurements
4. Setosa is perfectly separable in just one question — Versicolor and Virginica need more
