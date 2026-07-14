# Data Cleaning and Preparation: NYC Airbnb 2019

## Project Overview

This project demonstrates a complete **data cleaning and preprocessing pipeline** using **Python** and **pandas** on the **2019 New York City Airbnb dataset**. The objective is to transform a raw dataset containing missing values, duplicate records, inconsistent formatting, incorrect data types, and outliers into a clean, analysis-ready dataset suitable for visualization, statistical analysis, and machine learning.

The project follows industry-standard data preprocessing practices, with each transformation carefully documented to ensure transparency and reproducibility.

---

## Objectives

- Assess the overall quality of the raw dataset.
- Handle missing values using appropriate imputation techniques.
- Remove duplicate records.
- Correct incorrect data types.
- Standardize categorical data.
- Detect and handle outliers.
- Generate a clean dataset ready for analysis.
- Compare dataset quality before and after cleaning.

---

## 🛠 Tech Stack

- **Language:** Python 3.x
- **Libraries:**
  - pandas
  - numpy
- **Environment:** Jupyter Notebook

---

## Dataset

**Dataset:** `AB_NYC_2019.csv`

The dataset contains Airbnb listings in New York City for 2019, including:

- Listing ID
- Host Information
- Neighbourhood
- Room Type
- Price
- Minimum Nights
- Number of Reviews
- Last Review Date
- Reviews Per Month
- Availability
- Calculated Host Listings Count

**Output Dataset:**

```
AB_NYC_2019_Cleaned.csv
```

---

## Data Cleaning Pipeline

### 1. Data Quality Assessment

Performed an initial inspection of the dataset by analyzing:

- Dataset shape
- Column information
- Missing values
- Duplicate records
- Data types
- Descriptive statistics
- Invalid values

---

### 2. Missing Value Treatment

#### Text Columns

Missing values in:

- `name`
- `host_name`

were replaced with:

```
Unknown
```

to preserve listing records without introducing misleading information.

#### Numerical Column

Missing values in:

```
reviews_per_month
```

were replaced with:

```
0.0
```

only for listings that had zero reviews.

#### Date Column

```
last_review
```

was intentionally left as `NaT` (Not a Time) since imputing dates would introduce inaccurate temporal information.

---

### 3. Duplicate Removal

- Identified duplicate records.
- Removed exact duplicate rows.
- Reset the DataFrame index after deletion.

---

### 4. Data Type Corrections

Converted:

- `id`
- `host_id`

from numeric values to **string** to prevent unintended mathematical operations.

Converted:

```
last_review
```

into the pandas **datetime** format for proper date handling.

---

### 5. Data Standardization

Standardized categorical columns by:

- Removing leading spaces
- Removing trailing spaces
- Applying Title Case formatting

Columns cleaned:

- neighbourhood_group
- neighbourhood
- room_type

---

### 6. Outlier Detection & Handling

#### Price

- Removed listings priced at **$0**
- Applied the **Interquartile Range (IQR)** method to cap extremely high prices while preserving premium listings.

#### Minimum Nights

Values greater than:

```
365 nights
```

were capped at **365**, representing the practical upper limit for short-term rentals.

---

## Before vs After Cleaning

The notebook generates a comparison report showing improvements in data quality, including:

- Missing values removed
- Duplicate records removed
- Data type corrections
- Invalid values eliminated
- Outliers handled
- Dataset ready for analysis

---

## Project Structure

```
NYC-Airbnb-Data-Cleaning/
│
├── AB_NYC_2019.csv
├── Cleaning_Data.ipynb
├── AB_NYC_2019_Cleaned.csv
├── README.md
```

---

## Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Missing Value Imputation
- Duplicate Detection
- Data Type Conversion
- Feature Standardization
- Outlier Detection
- Pandas Data Manipulation
- Data Quality Assessment

---

## Libraries Used

```python
import pandas as pd
import numpy as np
```

---

## Learning Outcomes

By completing this project, you will gain practical experience in:

- Building a structured data cleaning workflow
- Preparing raw datasets for analytics and machine learning
- Applying best practices in data preprocessing
- Producing reproducible and well-documented data pipelines

---

## License

This project is intended for educational and portfolio purposes. The dataset is publicly available from **Inside Airbnb** and **Kaggle**.