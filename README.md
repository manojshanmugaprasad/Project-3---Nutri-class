NutriClass: Food Classification Using Nutritional Data

Project Overview
NutriClass is a machine learning project that classifies food items based on their nutritional attributes such as calories, protein, carbohydrates, fat, and sugar.  
The project demonstrates a complete end-to-end ML pipeline including data preprocessing, exploratory data analysis (EDA), feature engineering, multi-class classification, model evaluation, and deployment readiness.

This system can be used in real-world applications like smart diet planning, food logging systems, and nutrition-based recommendation platforms.


Problem Statement
With increasing dietary awareness, accurately classifying food items based on nutritional values is essential.  
This project aims to build a robust multi-class classification model that predicts the exact food name using nutritional data.


Skills & Technologies Used
Data Preprocessing
Exploratory Data Analysis (EDA)
Feature Engineering
Multi-class Classification
Model Evaluation
Model Deployment (Pickle)
Python, Pandas, NumPy
Scikit-learn, XGBoost
 Matplotlib, Seaborn


Exploratory Data Analysis (EDA)
The following EDA techniques were performed:
- Categorical feature analysis (unique food classes)
- Correlation heatmap of nutritional features
- Boxplots for outlier detection
- Skewness analysis of numerical features
- Class distribution visualization

EDA helped in understanding feature relationships, detecting outliers, and deciding preprocessing steps.


Data Preprocessing
- Missing values were handled by removal
- Duplicate records were removed
- Outliers were capped using the IQR method
- Numerical features were standardized using StandardScaler

---

Feature Engineering
One-Hot Encoding was demonstrated for categorical understanding
Label Encoding was used for model training to ensure compatibility with traditional ML classifiers
Feature scaling was applied to improve model performance

Models Trained
The following machine learning models were trained and evaluated:
- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Gradient Boosting Classifier
- XGBoost Classifier

 Model Evaluation
Models were evaluated using:
- Accuracy
- Precision, Recall, F1-score
- Confusion Matrix

After comparison, **Random Forest** was selected as the final model due to its high accuracy, stability, and ability to handle non-linear nutritional data effectively.

Deployment
The final trained model was saved using Joblib for deployment.  
The preprocessing scaler was also saved to ensure consistent transformations during inference.

This enables the model to be reused in real-time applications without retraining.

Final Conclusion
NutriClass successfully demonstrates a complete machine learning workflow for food classification using nutritional data.  
The project is scalable, deployable, and suitable for real-world dietary and health-related applications.



## 📁 Project Structure

