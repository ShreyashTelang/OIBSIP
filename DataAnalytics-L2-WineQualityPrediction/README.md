# Wine Quality Prediction using Machine Learning

## Project Overview

This project focuses on predicting the quality of wine using supervised machine learning algorithms. The objective is to classify wines as either **Good** or **Bad** based on their physicochemical properties, such as acidity, density, alcohol content, sulphates, and pH.

The project follows a complete machine learning workflow, including data exploration, preprocessing, feature engineering, model training, evaluation, and comparison. Three classification algorithms—Random Forest, Stochastic Gradient Descent (SGD), and Support Vector Classifier (SVC)—are implemented and evaluated to identify the most suitable model for deployment.

---

## Objectives

- Load and inspect the Wine Quality dataset.
- Perform Exploratory Data Analysis (EDA).
- Analyze the distribution of wine quality scores.
- Handle class imbalance through target feature engineering.
- Train multiple machine learning classification models.
- Evaluate and compare model performance.
- Identify the most important features influencing wine quality.
- Recommend the best-performing model for deployment.

---

## Dataset

The project uses the **Wine Quality Dataset (WineQT.csv)**.

The dataset contains physicochemical properties of red wine samples and their corresponding quality scores.

### Features

| Feature | Description |
|----------|-------------|
| Fixed Acidity | Amount of fixed acids |
| Volatile Acidity | Amount of volatile acids |
| Citric Acid | Citric acid concentration |
| Residual Sugar | Sugar remaining after fermentation |
| Chlorides | Salt concentration |
| Free Sulfur Dioxide | Free SO₂ concentration |
| Total Sulfur Dioxide | Total SO₂ concentration |
| Density | Density of wine |
| pH | Acidity level |
| Sulphates | Sulphate concentration |
| Alcohol | Alcohol percentage |
| Quality | Wine quality score (Target Variable) |

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Project Workflow

### 1. Data Loading and Inspection

- Load the dataset
- Inspect dataset dimensions
- Check data types
- Identify missing values
- Remove duplicate records
- Generate descriptive statistics

---

### 2. Exploratory Data Analysis

The following analyses were performed:

- Distribution of wine quality scores
- Distribution plots for all chemical properties
- Correlation heatmap
- Feature relationship analysis

---

### 3. Class Imbalance Analysis

The original dataset contains multiple quality scores ranging from low to high.

Most samples belong to quality scores **5** and **6**, while very few belong to scores such as **3**, **4**, or **8**, creating an imbalanced dataset.

To simplify the classification problem and improve model performance, the quality scores were converted into binary classes:

- Good Wine (Quality ≥ 7)
- Bad Wine (Quality < 7)

---

### 4. Data Preprocessing

- Feature selection
- Binary target encoding
- Feature scaling using StandardScaler
- Stratified train-test split (80:20)

---

### 5. Machine Learning Models

The following classification models were trained and evaluated:

- Random Forest Classifier
- Stochastic Gradient Descent (SGD) Classifier
- Support Vector Classifier (SVC)

---

### 6. Model Evaluation

Each model was evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix

A comparison table was created to summarize the performance of all three models.

---

### 7. Feature Importance

Feature importance was extracted from the Random Forest model to determine which physicochemical properties have the greatest influence on wine quality prediction.

---

## Visualizations

The notebook includes the following visualizations:

- Quality Score Distribution
- Distribution Plots of Chemical Features
- Correlation Heatmap
- Confusion Matrix for Random Forest
- Confusion Matrix for SGD
- Confusion Matrix for SVC
- Random Forest Feature Importance
- Model Accuracy Comparison

---

## Results

After training and evaluating all three classifiers:

- Random Forest achieved the highest overall classification performance.
- Support Vector Classifier produced competitive results after feature scaling.
- SGD Classifier trained significantly faster but generally achieved lower accuracy than the other models.

The Random Forest model demonstrated the best balance between predictive performance, robustness, and interpretability.

---

## Key Insights

- Alcohol content is one of the strongest positive indicators of wine quality.
- Higher volatile acidity generally has a negative effect on wine quality.
- Sulphates and citric acid also contribute positively to quality prediction.
- The dataset exhibits class imbalance, making binary classification more suitable than predicting all individual quality scores.
- Random Forest effectively captures complex relationships between chemical properties and wine quality.

---

## Conclusion

This project demonstrates the application of supervised machine learning techniques for predicting wine quality based on physicochemical characteristics.

Among the three models evaluated, **Random Forest** proved to be the most suitable for deployment due to its superior predictive performance, robustness, and ability to identify the most influential features. While Support Vector Classifier also produced competitive results, Random Forest provided better overall accuracy and interpretability. SGD Classifier offered the fastest training time but achieved comparatively lower performance.

This workflow illustrates the complete machine learning pipeline, from data preprocessing and feature engineering to model evaluation and interpretation.

---

## Project Structure

```
Wine-Quality-Prediction/
│
├── WineQT.csv
├── Wine_Quality_Prediction.ipynb
└── README.md
```

---

## Required Libraries

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- jupyter

Install manually if needed:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

---

## Future Improvements

- Predict the original multi-class quality scores instead of binary classification.
- Address class imbalance using techniques such as SMOTE or class weighting.
- Perform hyperparameter tuning using GridSearchCV or RandomizedSearchCV.
- Evaluate additional models such as XGBoost, LightGBM, and CatBoost.
- Deploy the trained model as a web application using Streamlit or Flask.

---

## Author

**Shreyash Telang**

Machine Learning | Python | Space Technology

---

## License

This project is developed for educational and learning purposes. Feel free to use, modify, and distribute it with proper attribution.