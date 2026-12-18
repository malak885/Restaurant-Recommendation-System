# 360° Restaurant Analysis & Recommendation System

### An End-to-End Data Analytics and Machine Learning Project

## Overview

The 360° Restaurant Analysis & Recommendation System is a data-driven project designed to analyze restaurant and customer data, predict restaurant ratings, and provide personalized restaurant recommendations.

The project combines Exploratory Data Analysis (EDA), Feature Engineering, Machine Learning, and an interactive recommendation application to transform raw data into meaningful insights and practical recommendations.

By considering customer preferences, restaurant characteristics, budget compatibility, and geographical distance, the system aims to help users discover restaurants that best match their needs.

## Project Objectives

- Explore restaurant and customer data to identify meaningful patterns.
- Analyze restaurant characteristics and customer preferences.
- Identify factors associated with restaurant ratings.
- Apply feature engineering to improve predictive modeling.
- Build and compare Machine Learning classification models.
- Develop a personalized restaurant recommendation system.
- Create an interactive application for generating restaurant recommendations.

## Dataset Description

The project uses five interconnected datasets:

| Dataset | Description |
|---|---|
| Restaurants | Restaurant information and characteristics |
| Restaurant Cuisines | Cuisine categories associated with each restaurant |
| Consumers | Customer demographic and lifestyle information |
| Consumer Preferences | Customers' preferred cuisines |
| Ratings | Historical customer ratings |

The datasets are integrated using customer and restaurant identifiers to create a unified dataset for analysis and modeling.

## Data Preprocessing & Feature Engineering

Several preprocessing and feature engineering techniques were applied:

- Merging multiple datasets using common identifiers.
- Handling missing values.
- Encoding categorical variables using Label Encoding.
- Preparing numerical and categorical features for Machine Learning.
- Calculating geographical distances using the Haversine Formula.
- Creating customer-restaurant compatibility features.

### Engineered Features

| Feature | Description |
|---|---|
| Distance_km | Geographical distance between the customer and restaurant |
| Cuisine_Match | Indicates whether a restaurant matches the customer's preferred cuisine |
| Budget_Match | Measures compatibility between customer budget and restaurant price |
| Lifestyle_Score | Designed to represent compatibility with customer lifestyle preferences |

## Exploratory Data Analysis

The analysis focuses on understanding the relationships between restaurant characteristics, customer preferences, and restaurant ratings.

Key areas of exploration include:

- Customer demographics and lifestyle characteristics.
- Restaurant cuisines and price categories.
- Customer preferences and restaurant selection.
- Restaurant ratings and their distributions.
- Relationships between restaurant features and customer ratings.

## Machine Learning

The project formulates restaurant rating prediction as a multi-class classification problem.

Three classification algorithms were explored and compared:

- Random Forest Classifier
- Logistic Regression
- Decision Tree Classifier

### Model Evaluation

The dataset was divided into training and testing sets using an 80/20 split with stratification.

| Model | Test Accuracy |
|---|---:|
| Random Forest | 70% |
| Logistic Regression | 50% |
| Decision Tree | 80% |

The Decision Tree achieved the highest test accuracy among the evaluated models.

The saved application model is Random Forest (`best_model.pkl`).

**Note:** The test set contains only 10 records. Therefore, the reported accuracy values should be interpreted cautiously and further validated using a larger dataset and cross-validation.

## Restaurant Recommendation System

A personalized recommendation pipeline was developed to rank restaurants based on customer information and preferences.

### User Options

**1. Existing Customer**

Users can select an existing Customer ID to retrieve:
- Customer profile information.
- Stored cuisine preferences.

**2. New Customer**

New users can enter their information, including:
- Lifestyle preferences.
- Transportation method.
- Marital status and children.
- Occupation.
- Budget.
- Geographical coordinates.
- Preferred cuisine.

### Recommendation Workflow

1. Retrieve customer information and preferences.
2. Generate candidate restaurants.
3. Calculate geographical distance using the Haversine Formula.
4. Identify cuisine compatibility.
5. Calculate budget compatibility.
6. Prepare and encode model input features.
7. Predict restaurant ratings using the trained model.
8. Rank restaurants according to predicted ratings.
9. Display the top five recommended restaurants.

### Recommendation Results

For each recommended restaurant, the application displays:

- Restaurant name.
- Predicted rating.
- Available cuisines.
- Cuisine match.
- Price category.
- Budget match.
- Distance in kilometers.
- Parking availability.
- Smoking policy.
- Alcohol service.
- Restaurant area.

## Interactive Web Application

The project includes a Streamlit application that allows users to interact with the recommendation system.

### Main Features

- Existing customer identification.
- New customer information input.
- Customer profile visualization.
- Cuisine preference display.
- Personalized restaurant recommendations.
- Interactive presentation of the top five restaurants.

### Application Technologies

- Streamlit
- Python
- Pandas
- NumPy
- Joblib
- Scikit-learn

## Technologies & Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib |
| Machine Learning | Scikit-learn |
| Model Persistence | Joblib |
| Application Development | Streamlit |
| Data Storage | Excel |
| Development Environment | Jupyter Notebook |

## Project Structure

```text
Restaurant-Analysis/
│
├── app.py
├── app.css
├── Machine_project2.ipynb
│
├── Final Project Roaad.xlsx
│
├── best_model.pkl
├── categorical_cols.pkl
├── feature_columns.pkl
├── label_encoders.pkl
│
├── requirements.txt
│
└── README.md
```

## Installation & Usage

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Restaurant-Analysis
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser, allowing you to explore customer information and generate personalized restaurant recommendations.

## Future Improvements

- Increase dataset size to improve model reliability.
- Apply cross-validation for more robust model evaluation.
- Explore additional Machine Learning algorithms.
- Improve recommendation ranking using customer similarity.
- Enhance the recommendation system with more advanced personalization techniques.
- Improve application usability and visualization.





---

*Turning restaurant data into meaningful insights and personalized recommendations.*
