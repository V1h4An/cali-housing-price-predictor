# cali-housing-price-predictor
An AI-based system using a Random Forest Regressor to predict California housing prices with 83% accuracy.
# California Housing Price Predictor

This project implements an end-to-end machine learning pipeline to predict the median house value for various districts in California. [cite_start]Using geographic and demographic data, the system provides accurate real estate valuations through a tuned ensemble model[cite: 20, 224].

## Project Overview

[cite_start]The core of this system is a **Random Forest Regressor** trained on the California Housing dataset[cite: 108, 225]. The project includes comprehensive data cleaning, feature engineering, and hyperparameter optimization to ensure robust performance.

### Key Features
* [cite_start]**Data Cleaning:** Handled missing data by removing rows with null values in the `total_bedrooms` column[cite: 74, 89].
* [cite_start]**Feature Engineering:** Developed derived features including `bedroom_ratio` (bedrooms per room) and `household_rooms` (rooms per household) to improve predictive power[cite: 39, 90].
* [cite_start]**Preprocessing:** Utilized `OneHotEncoder` for categorical location data and `StandardScaler` for feature normalization[cite: 105, 107].
* [cite_start]**Model Optimization:** Employed `GridSearchCV` with 5-fold cross-validation to determine the best parameters, including a `max_depth` of 8 and 300 `n_estimators`[cite: 112, 124, 163].

## Model Performance

The final model was evaluated on a 20% hold-out test set with the following results:
* [cite_start]**R² Score:** 0.83 (The model explains 83% of the variance in housing prices)[cite: 121, 227].
* [cite_start]**RMSE:** $48,488 (Average prediction error)[cite: 121, 227].

[cite_start]Analysis indicates that **median income** is the most significant predictor of house value, followed by the engineered **household rooms** metric[cite: 127, 128].

## Technologies Used

* **Language:** Python 3
* [cite_start]**Libraries:** Pandas, Scikit-learn, NumPy, Matplotlib, Seaborn, Joblib [cite: 81-83].
* [cite_start]**Environment:** Jupyter Notebook[cite: 84].

## File Structure

* `AI_proj.ipynb`: The main notebook containing analysis, visualizations, and the ML pipeline.
* [cite_start]`housing.csv`: The cleaned dataset consisting of 20,433 instances[cite: 7, 225].
* [cite_start]`scaler.pkl`: Serialized `StandardScaler` object used for feature scaling[cite: 114].
* [cite_start]`8139_VIhaanMishra - Activity 4_ Project Submission.docx`: Full project report detailing the methodology[cite: 1].

---
**Developer:** Vihaan Mishra  
[cite_start]**Organization:** School of Computer Engineering, KIIT Deemed to be University [cite: 194, 198]  
[cite_start]**Project Date:** November 2025 [cite: 201]
