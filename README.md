# Bengaluru House Price Prediction 


Predicting house prices in **Bengaluru** using machine learning — a classic real-world regression project showcasing complete data science workflow.

##  Objective

Build a reliable model to predict residential property prices in Bengaluru based on features such as:
- location
- total square feet
- number of bathrooms & bedrooms (BHK)
- balcony
- area type (Built-up, Plot, Carpet...)

##  Dataset

- **Source**: [Kaggle - Bengaluru House Price Data](https://www.kaggle.com/datasets/amitabhajoy/bengaluru-house-price-data)
- **Size**: ~13,320 property records
- **Features**: area_type, availability, location, size, society, total_sqft, bath, balcony, price

## ✨ Key Visualizations
### Price Distribution (Before Outlier Removal)
![Price Distribution Before](images/Screenshot%20(price%20distribution%20before).png)

### Most Expensive Locations in Bengaluru
![Top Expensive Locations](images/Screenshot%20(Most%20Expensive%20Location).png)

### Feature Correlation Heatmap
![Correlation Heatmap](images/Screenshot%20(correlation%20heatmap).png)

### Actual vs Predicted Prices
![Actual vs Predicted](images/Screenshot%20(actual%20versus%20predicted).png)

### Model Performance Summary
![Model Evaluation](images/Screenshot%20(model%20performance%20evaluation).png)

## 🏆 Model Performance

| Model                | R² Score | MAE (₹ Lakhs) | RMSE (₹ Lakhs) |
|----------------------|----------|---------------|----------------|
| Linear Regression    | 0.626    | 30            | 47-48          |



##  Tech Stack

- Python 3.8+
- Pandas · NumPy
- Matplotlib · Seaborn
- Scikit-learn
- Jupyter Notebook

## Key Insights
- Location is the most important factor affecting house price.
- Total square feet and number of bathrooms also have strong positive influence.
- Balcony has weaker correlation with price.
- Outliers and extreme properties are present and require careful handling.

## How to Run
1. Open `Bengaluru_House_Price_Predictions.ipynb` in Jupyter Notebook or VS Code.
2. Make sure the dataset CSV is in the same folder.
3. Run cells sequentially from top to bottom.
