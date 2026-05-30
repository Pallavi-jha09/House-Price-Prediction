# House Price Prediction using Linear Regression

## Overview
This project focuses on predicting house prices using machine learning techniques. The goal is to understand how different housing features influence the final price and to build a simple yet effective regression model.

The model is trained using Linear Regression and evaluated on real-world style housing data.

---

## Dataset Information
The dataset contains the following features:

- Average Area Income  
- Average House Age  
- Average Number of Rooms  
- Average Number of Bedrooms  
- Area Population  
- Price (Target Variable)  
- Address (Dropped during preprocessing)

---

## Project Workflow

### 1. Data Understanding
- Loaded and explored dataset structure
- Checked data types and missing values

### 2. Data Preprocessing
- Removed unnecessary columns (Address)
- Encoded categorical features if required
- Defined independent and dependent variables

### 3. Model Building
- Applied Linear Regression algorithm
- Split dataset into training and testing sets (80/20 split)

### 4. Model Evaluation
- Evaluated performance using:
  - Mean Squared Error (MSE)
  - R² Score

### 5. Visualization
- Plotted Actual vs Predicted values to analyze model performance

---

## Results
The model was able to capture the relationship between features and house prices reasonably well. The evaluation metrics and visualization indicate a good fit for a baseline regression model.

---

## Tech Stack
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Scikit-learn  

---

## Learning Outcome
Through this project, I gained practical experience in:
- Data preprocessing techniques  
- Feature selection  
- Building regression models  
- Model evaluation methods  
- Data visualization for insights  

---

## Future Improvements
- Try advanced regression models (Ridge, Lasso)
- Feature engineering for better accuracy
- Hyperparameter tuning