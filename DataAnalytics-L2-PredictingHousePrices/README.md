# House Price Prediction using Linear Regression

## Project Overview

This project develops a **House Price Prediction** model using **Linear Regression**, a supervised machine learning algorithm. The objective is to predict house prices based on various property features such as area, number of bedrooms, bathrooms, parking spaces, furnishing status, and location-related amenities.

The project follows a complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and interpretation. Additionally, a **Ridge Regression** model is implemented to compare performance with the standard Linear Regression model.

---

## Objectives

- Load and inspect the housing dataset.
- Perform Exploratory Data Analysis (EDA).
- Handle missing values and encode categorical features.
- Identify the most influential features affecting house prices.
- Train a Linear Regression model.
- Evaluate model performance using regression metrics.
- Compare Linear Regression with Ridge Regression.
- Interpret feature coefficients and derive business insights.

---

## Dataset

The dataset contains information about residential properties and their selling prices.

### Features Included

| Feature | Description |
|---------|-------------|
| Price | Selling price of the house (Target Variable) |
| Area | Total area of the house (square feet) |
| Bedrooms | Number of bedrooms |
| Bathrooms | Number of bathrooms |
| Stories | Number of floors |
| Main Road | Whether the property is connected to the main road |
| Guest Room | Availability of guest room |
| Basement | Availability of basement |
| Hot Water Heating | Hot water heating facility |
| Air Conditioning | Air conditioning availability |
| Parking | Number of parking spaces |
| Preferred Area | Located in a preferred residential area |
| Furnishing Status | Furnished, Semi-furnished, or Unfurnished |

---

## Technologies Used

- **Python**
- **Jupyter Notebook**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Scikit-learn**

---

## Project Workflow

### 1. Data Loading and Inspection

- Load the dataset
- Check dataset dimensions
- Inspect data types
- Identify missing values
- Generate descriptive statistics

---

### 2. Exploratory Data Analysis (EDA)

The following analyses were performed:

- Distribution of house prices
- Summary statistics
- Correlation analysis
- Relationship between numerical variables

---

### 3. Feature Selection

The following features were identified as strong predictors of house prices:

- Area
- Number of Bedrooms
- Number of Bathrooms
- Stories
- Parking
- Air Conditioning
- Preferred Area
- Furnishing Status
- Main Road Access

Categorical variables were converted into numerical format using **One-Hot Encoding** before model training.

---

### 4. Data Preprocessing

- Missing value verification
- One-Hot Encoding for categorical variables
- Feature preparation
- Train-Test Split (80:20)

---

### 5. Model Development

Two regression models were trained:

- **Linear Regression**
- **Ridge Regression** (Regularized Linear Regression)

---

### 6. Model Evaluation

The models were evaluated using:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R² Score)

---

## Model Performance

| Model | RMSE | R² Score |
|------|-------------:|---------:|
| Linear Regression | **1,324,506.96** | **0.6529** |
| Ridge Regression | **1,325,320.44** | **0.6525** |

### Performance Analysis

- The **Linear Regression** model achieved an **R² score of approximately 65.3%**, indicating that it explains a significant portion of the variation in house prices.
- The **RMSE of approximately ₹1.32 million** indicates the average prediction error between actual and predicted prices.
- Ridge Regression produced performance very similar to Linear Regression, suggesting that regularization had only a minimal effect on this dataset.
- Based on these results, **Linear Regression slightly outperformed Ridge Regression** and was selected as the preferred model.

---

## Visualizations

The notebook includes:

- Distribution of House Prices
- Correlation Heatmap
- Actual vs Predicted Prices
- Residual Plot
- Feature Coefficient Analysis

---

## Key Findings

- **House area** has the strongest positive impact on property price.
- Houses with **more bathrooms** and **parking spaces** generally command higher prices.
- Properties equipped with **air conditioning** tend to have higher market values.
- Houses located in **preferred residential areas** are typically priced higher than similar properties elsewhere.
- The residual plot indicates that prediction errors are reasonably well distributed, suggesting that the linear regression assumptions are largely satisfied.

---

## Business Insights

- Developers can increase property value by optimizing floor area and adding premium amenities such as air conditioning and parking.
- Buyers looking for budget-friendly homes should consider properties outside preferred residential areas.
- Real estate agencies can prioritize marketing larger, well-furnished homes located in desirable neighborhoods.
- Investors may achieve higher returns by purchasing properties with expansion potential in developing locations.

---

## Project Structure

```
House-Price-Prediction/
│
├── Housing.csv
├── Predicting_House_Prices.ipynb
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

Install manually if required:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

---

## Future Improvements

- Implement **Lasso Regression** for feature selection.
- Explore advanced models such as **Random Forest Regressor**, **Gradient Boosting**, and **XGBoost**.
- Perform hyperparameter tuning using **GridSearchCV**.
- Add cross-validation for more robust model evaluation.
- Deploy the trained model as a web application using **Streamlit** or **Flask**.

---

## Author

**Shreyash Telang**

- Data Analytics
- Machine Learning
- Python
- Space Technology

---

## License

This project is created for educational and learning purposes. You are free to use, modify, and distribute it with appropriate attribution.

---

If you found this project useful, consider giving the repository a **star**!