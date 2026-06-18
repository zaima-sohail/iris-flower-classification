# Iris Flower Classification using Random Forest

## Project Overview

This project uses the Iris Flower Dataset to classify iris flowers into three species:

* Setosa
* Versicolor
* Virginica

A Random Forest Classifier is trained on the dataset to predict the flower species based on four features:

* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

The project also includes data visualization using Matplotlib and Seaborn to understand feature distributions, relationships, and outliers.

---

## Dataset

The Iris dataset is loaded from Scikit-Learn.

Dataset characteristics:

* Total Samples: 150
* Features: 4
* Classes: 3

Features:

1. Sepal Length (cm)
2. Sepal Width (cm)
3. Petal Length (cm)
4. Petal Width (cm)

Target Classes:

* 0 = Setosa
* 1 = Versicolor
* 2 = Virginica

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

---

## Data Visualization

### Scatter Plot

Scatter plots are used to visualize relationships between features and species.

### Histograms

Histograms show the distribution of each feature.

### Box Plots

Box plots help identify outliers and compare feature distributions.

---

## Machine Learning Model

Algorithm Used:

**Random Forest Classifier**

Steps:

1. Load dataset
2. Split data into training and testing sets
3. Train Random Forest model
4. Make predictions
5. Evaluate model performance

---

## Model Performance

Results obtained:

* Accuracy: 100%
* Precision: 1.00
* Recall: 1.00
* F1-Score: 1.00

Confusion Matrix:

| Actual/Predicted | Setosa | Versicolor | Virginica |
| ---------------- | ------ | ---------- | --------- |
| Setosa           | 10     | 0          | 0         |
| Versicolor       | 0      | 9          | 0         |
| Virginica        | 0      | 0          | 11        |

The model correctly classified all test samples.

---

## How to Run

1. Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

2. Run the Python script:

```bash
python iris_prediction.py
```

3. View generated visualizations and model evaluation results.

---

## Conclusion

The Random Forest Classifier achieved excellent performance on the Iris dataset with 100% accuracy. Data visualization showed clear separation between species, especially when using petal measurements, making the dataset highly suitable for classification tasks.

