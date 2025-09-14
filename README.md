# 🍽️ Restaurant Rating Prediction  

## 📌 Objective  
This project aims to build a **machine learning model** to predict the **aggregate rating of a restaurant** based on features such as location, cuisine, cost, and user votes. The project is developed as part of **Cognifyz Internship – Task 1**.  
---

## 📂 Dataset  
- **Source:** [Zomato Restaurant Dataset (Kaggle)](https://www.kaggle.com/datasets/shrutimehta/zomato-restaurants-data)  
- The dataset contains details of restaurants including:  
  - Name  
  - Location  
  - Cuisines  
  - Average cost for two  
  - Votes  
  - Aggregate rating (target variable)  

---

## ⚙️ Workflow  
1. **Data Preprocessing**  
   - Handling missing values  
   - Encoding categorical features using `LabelEncoder`  
   - Splitting data into training and testing sets  

2. **Model Training**  
   - Linear Regression (baseline model)  
   - Decision Tree Regressor (improved performance)  

3. **Evaluation Metrics**  
   - Mean Squared Error (MSE)  
   - R² Score  

4. **Feature Importance**  
   - Analyzed using Decision Tree Regressor  
   - Visualized with bar plots  

---

## 📊 Results  
- Both Linear Regression and Decision Tree models were tested.  
- Evaluation metrics show that **Decision Tree performed better** in predicting restaurant ratings.  
- Feature importance analysis revealed that **votes, location, and cost** significantly influence ratings.  

---

## 🚀 How to Run  
1. Clone this repository:
   ```bash
   git clone https://github.com/Kaluri_Vamshi16/Cognifyz_Task1.git
   cd Cognifyz_Task1
