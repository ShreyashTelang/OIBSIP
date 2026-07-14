# Customer Segmentation using K-Means Clustering

## Project Overview

Customer segmentation is a crucial business strategy that helps organizations understand their customers based on purchasing behavior. In this project, **K-Means Clustering**, an unsupervised machine learning algorithm, is applied to segment customers into meaningful groups using behavioral features derived from the iFood customer dataset.

The project follows a complete machine learning pipeline—from data preprocessing and feature engineering to clustering, visualization, and interpretation. The resulting customer segments can help businesses design targeted marketing campaigns, improve customer retention, and optimize resource allocation.

---

## Objectives

- Load and inspect the customer dataset.
- Handle missing values and remove inconsistent records.
- Perform descriptive statistical analysis.
- Engineer behavioral features for customer segmentation.
- Apply **RFM (Recency, Frequency, Monetary)** analysis.
- Normalize data using **StandardScaler**.
- Determine the optimal number of clusters using the **Elbow Method**.
- Build customer segments using **K-Means Clustering**.
- Visualize clusters using scatter plots.
- Profile each cluster based on purchasing behavior.
- Provide actionable marketing recommendations for each customer segment.

---

## Dataset

The project uses the **iFood Customer Personality Analysis Dataset**, which contains customer demographics, purchase history, campaign responses, and product spending information.

### Key Features

| Feature | Description |
|---------|-------------|
| Income | Annual customer income |
| Recency | Days since last purchase |
| NumWebPurchases | Purchases made through the website |
| NumCatalogPurchases | Purchases made via catalog |
| NumStorePurchases | Purchases made in physical stores |
| MntWines | Amount spent on wine |
| MntFruits | Amount spent on fruits |
| MntMeatProducts | Amount spent on meat products |
| MntFishProducts | Amount spent on fish products |
| MntSweetProducts | Amount spent on sweets |
| MntGoldProds | Amount spent on gold products |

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

## Machine Learning Workflow

### 1. Data Preprocessing

- Dataset inspection
- Data type verification
- Missing value analysis
- Duplicate removal
- Data cleaning

---

### 2. Feature Engineering

The following customer behavioral features were created:

- **Recency** – Days since the customer's last purchase.
- **Purchase Frequency** – Total purchases across all channels.
- **Total Spending (Monetary Value)** – Total amount spent on all product categories.
- **Customer Lifetime Value (CLV)** – Estimated using total customer spending.

These features form the basis of the clustering model.

---

### 3. Exploratory Data Analysis

Performed statistical analysis including:

- Average Purchase Value
- Purchase Frequency
- Customer Lifetime Value
- Mean
- Median
- Mode
- Standard Deviation

---

### 4. Feature Scaling

Since K-Means is distance-based, selected features were standardized using **StandardScaler** to ensure equal contribution during clustering.

---

### 5. K-Means Clustering

The K-Means algorithm was used to partition customers into groups with similar purchasing behaviors.

The **Elbow Method** was used to determine the optimal number of clusters by analyzing the Within-Cluster Sum of Squares (WCSS).

---

### 6. Cluster Visualization

Customer segments were visualized using scatter plots:

- Recency vs Total Spending
- Purchase Frequency vs Total Spending

Different colors represent different customer clusters.

---

### 7. Cluster Profiling

Each cluster was analyzed by calculating average values of:

- Recency
- Purchase Frequency
- Total Spending
- Income

This helped identify different customer personas.

---

## Visualizations

The notebook contains the following visualizations:

- Elbow Method
- Customer Segmentation (Recency vs Spending)
- Customer Segmentation (Frequency vs Spending)
- Customer Distribution by Cluster
- Correlation Heatmap
- Cluster Profile Summary

---

## Results

The clustering model successfully grouped customers based on purchasing behavior.

Typical customer segments include:

### High-Value Customers

- High purchase frequency
- High spending
- Recent purchases

**Marketing Strategy**

- VIP membership
- Premium rewards
- Early product launches
- Exclusive offers

---

### Regular Customers

- Moderate spending
- Consistent purchases

**Marketing Strategy**

- Personalized recommendations
- Cross-selling
- Loyalty programs
- Bundle offers

---

### At-Risk Customers

- Long time since last purchase
- Previously active customers

**Marketing Strategy**

- Win-back campaigns
- Personalized coupons
- Email reminders
- Limited-time discounts

---

### Low-Value Customers

- Low purchase frequency
- Low spending

**Marketing Strategy**

- Introductory discounts
- Product awareness campaigns
- Seasonal promotions
- Free shipping offers

---

## Key Business Insights

- High-value customers contribute a significant portion of total revenue and should be retained through loyalty initiatives.
- Customers with high recency values may be at risk of churn and require re-engagement campaigns.
- Moderate spenders represent strong opportunities for upselling and cross-selling.
- Low-value customers can be nurtured through personalized promotions to increase purchase frequency.
- Customer segmentation enables more efficient marketing by targeting each group with relevant offers instead of applying a one-size-fits-all strategy.

---

## Project Structure

```
Customer-Segmentation-KMeans/
│
├── ifood_df.csv
├── Customer_Segmentation_Analysis.ipynb
└── README.md
```

---

## Required Libraries

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

Install manually if needed:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

---

## Future Enhancements

- Hierarchical Clustering
- DBSCAN for density-based clustering
- Gaussian Mixture Models (GMM)
- Interactive dashboard using Plotly or Power BI
- Customer Churn Prediction
- Customer Lifetime Value Prediction using Machine Learning
- Automated segmentation pipeline for real-time customer analysis

---

## Author

**Shreyash Telang**

- Data Analytics
- Machine Learning
- Python
- Space Technology

---

## License

This project is developed for educational and learning purposes. Feel free to use, modify, and distribute it with appropriate attribution.

---

If you found this project helpful, consider giving the repository a star!