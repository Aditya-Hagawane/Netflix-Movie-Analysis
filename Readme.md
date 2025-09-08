# 🎬 Netflix Movie Analysis & Hit Prediction

This project predicts whether a Netflix movie will be a **Hit or Flop** using Machine Learning models.

---

## 📊 Steps in the Project
1. **Data Cleaning & Preprocessing**  
   - Handled missing values, dropped unnecessary columns  
   - Converted date fields, encoded categorical data  

2. **Exploratory Data Analysis (EDA)**  
   - Visualized Hit vs Flop distribution  
   - Genre-wise Hit rates  
   - Budget vs Revenue (log scale)  
   - Country-wise analysis  

3. **Feature Engineering**  
   - Created `date_added_days`  
   - One-hot encoded genres, country, and language  

4. **Model Training**  
   - Trained multiple models: Logistic Regression, Decision Tree, Random Forest, XGBoost, SVM, KNN, Naïve Bayes  

5. **Model Evaluation**  
   - Compared models using Accuracy, Precision, Recall, F1-score, ROC-AUC  
   - Visualized Confusion Matrices, ROC Curves, and feature importance  

---

## 🚀 Results
- **XGBoost** performed best with **ROC-AUC ≈ 0.92**.  
- Top predictors: **Budget, Language, Country of origin, Vote Count**.  
- Ensemble methods (XGBoost, Random Forest) outperformed simpler models.  

---

## 🛠️ Tech Stack
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- scikit-learn, XGBoost  
- Jupyter Notebook  

---

## 📌 How to Run
1. Clone the repository  
2. Install dependencies:  
   ```bash
   pip install -r requirements.txt
