# Output – Wine Quality Prediction

## 1. Overview
This folder contains the documentation of the outputs generated during the Wine Quality Prediction project. The visualisations, model evaluation results, and analysis are available within the executed Jupyter Notebook.

## 2. Exploratory Data Analysis (EDA) Outputs

### Wine Quality Distribution
A distribution plot is used to understand how wine quality scores are spread across the dataset. It helps identify which quality ratings occur most frequently and whether the dataset has an imbalanced distribution.

### Feature Distribution Visualisations
Visualisations of the physicochemical properties help understand the distribution and variation of individual features, such as alcohol, acidity, density, and sulphates.

### Correlation Heatmap
The correlation heatmap displays relationships between numerical features. It helps identify positively and negatively correlated variables and understand which features may be useful for predicting wine quality.

## 3. Feature Engineering Output
The original wine quality scores are grouped into three categories:

- **Low Quality:** Lower quality ratings.
- **Medium Quality:** Intermediate quality ratings.
- **High Quality:** Higher quality ratings.

This transformation converts the original quality prediction problem into a classification problem with three categories.

## 4. Machine Learning Model Outputs

Three classification algorithms are trained and evaluated:

1. **Random Forest Classifier**
2. **SGD Classifier**
3. **Support Vector Classifier (SVC)**

Each model is trained using the training dataset and evaluated using the testing dataset.

## 5. Model Evaluation Results

The following evaluation outputs are generated for comparing model performance:

### Accuracy Score
Measures the proportion of correctly predicted observations.

### Classification Report
Provides precision, recall, F1-score, and support for each quality category. These metrics help evaluate how effectively each model identifies the different wine quality classes.

### Confusion Matrix
Shows the comparison between actual and predicted classes. It helps identify correct predictions and misclassifications for each category.

## 6. Feature Importance

The Random Forest model provides a feature importance analysis. This helps identify which physicochemical properties contribute most to the model's predictions.

## 7. Model Comparison

The performance of Random Forest, SGD, and SVC is compared using their evaluation results. This comparison helps understand the strengths and limitations of each algorithm and identify the better-performing model for this dataset.

## 8. Conclusion

The project outputs provide insights into wine quality distribution, relationships between physicochemical properties, and the performance of different machine learning classification algorithms.

All charts, evaluation metrics, confusion matrices, and feature importance results are available in the executed Jupyter Notebook.

**Note:** This folder documents the generated outputs. The visualisations and model evaluation results are embedded in the notebook rather than uploaded as separate image files.
