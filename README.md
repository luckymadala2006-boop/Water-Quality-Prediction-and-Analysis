# Water Quality Prediction and Analysis

## Project Overview
Water Quality Prediction and Analysis is a Machine Learning project that predicts whether a water sample is suitable for drinking based on its physical and chemical properties.

The project classifies water samples into two categories:
- **0 – Non-Potable (Unsafe)**
- **1 – Potable (Safe)**

## Problem Statement
Water quality depends on several physical and chemical parameters. Analyzing these parameters manually can be difficult. This project uses Machine Learning algorithms to analyze water quality data and predict water potability.

## Objectives
- Analyze water quality parameters.
- Handle missing values in the dataset.
- Build Machine Learning classification models.
- Compare model performance.
- Predict whether water is potable or non-potable.

## Dataset
The dataset contains the following features:

- pH
- Hardness
- Solids
- Chloramines
- Sulfate
- Conductivity
- Organic Carbon
- Trihalomethanes
- Turbidity
- Potability (Target)

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Machine Learning Algorithms
1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## Project Workflow
1. Dataset collection
2. Data exploration and visualization
3. Missing value analysis
4. Data preprocessing and median imputation
5. Training and testing data splitting
6. Model building and training
7. Model evaluation
8. Water potability prediction
9. Saving trained models

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 60.98% | 0.0000 | 0.0000 | 0.0000 |
| Decision Tree | 59.60% | 0.4813 | 0.4531 | 0.4668 |
| Random Forest | 66.31% | 0.6446 | 0.3047 | 0.4138 |

**Best Accuracy:** Random Forest – 66.31%

**Best F1-Score:** Decision Tree – 0.4668

## Project Files
- `water_potability.csv` – Dataset
- `Water_Quality_Prediction.ipynb` – Jupyter Notebook
- `logistic_regression.pkl` – Saved Logistic Regression model
- `decision_tree.pkl` – Saved Decision Tree model
- `random_forest.pkl` – Saved Random Forest model

## How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open the project notebook.
5. Run all cells to explore the dataset, train models, and view predictions.

## Future Scope
- Improve prediction accuracy using advanced algorithms.
- Integrate IoT sensors for real-time water quality monitoring.
- Develop a web or mobile application.
- Use larger datasets for better model performance.

## Conclusion
This project demonstrates how Machine Learning can be used for preliminary water potability prediction. Among the three implemented algorithms, Random Forest achieved the highest accuracy of 66.31%.

**Note:** This system is intended for preliminary analysis only. Predictions should not replace certified laboratory water quality testing.

## Author
**M. Rama Lakshmi**

B.Tech – Artificial Intelligence and Machine Learning

Vignan's Foundation for Science, Technology & Research (VFSTR)
