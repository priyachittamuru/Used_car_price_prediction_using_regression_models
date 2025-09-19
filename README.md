# 🚙 Used Car Price Prediction  

## 🌟 Overview  
The resale market for used cars is booming, but estimating a fair price is not always straightforward. Vehicle age, mileage, fuel type, and transmission all play a role in determining value.  
This project applies **machine learning regression models** to predict used car prices with improved accuracy, offering insights that benefit both sellers and buyers.  

---

## ❓ Challenge  
Pricing used cars is complex because traditional approaches fail to capture the influence of multiple interdependent factors.  
This project tackles the problem by building predictive models that learn from data, ensuring **fair and consistent pricing**.  

---

## 🎯 Project Goals  
- Prepare and clean the dataset for modeling.  
- Generate new variables such as **car_age**.  
- Explore data patterns and visualize key relationships.  
- Train and compare multiple regression algorithms.  
- Measure performance with **R², MAE, RMSE**.  
- Identify which features most strongly influence price.  

---

## 📂 Dataset  
- **Source**: [Kaggle – Vehicle Dataset (CarDekho)](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho)  
- **Features**:  
  - `name` – Car model  
  - `year` – Manufacturing year  
  - `selling_price` – Target variable (INR)  
  - `km_driven` – Kilometers driven  
  - `fuel` – Petrol/Diesel/CNG  
  - `seller_type` – Dealer/Individual/Trustmark dealer  
  - `transmission` – Manual/Automatic  
  - `owner` – First/Second/Third owner, etc.  

---

## 🔧 Approach  

### 🔹 Data Preprocessing  
- Removed duplicates and cleaned inconsistent entries.  
- Encoded categorical variables (`fuel`, `seller_type`, `transmission`, `owner`).  
- Engineered **car_age** from `year`.  
- Scaled numerical features where necessary.  

### 🔹 Exploratory Data Analysis  
- Analyzed distribution of `selling_price`.  
- Explored price variation with respect to `km_driven`, `year`, and `owner`.  
- Compared average prices across `fuel` and `transmission`.  

### 🔹 Model Building  
- Implemented baseline and advanced regressors.  
- Tuned hyperparameters using **cross-validation**.  
- Compared performance of all models.  

### 🔹 Evaluation  
- Measured accuracy using **R², MAE, RMSE**.  
- Plotted actual vs. predicted values to validate model fit.  

---

## 📊 Results  
- The **XGBoost tuned model** achieved the **best results**, outperforming other regression models in both accuracy and error metrics.  
- **Key influencing factors**: `car_age`, `km_driven`, `fuel`, and `owner`.  
- Model showed strong **generalization ability** on unseen data.  

---

## 🖥️ Tech Stack  
- **Language**: Python  
- **Libraries**: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost  
- **Environment**: Jupyter Notebook  

---

## 🚀 Future Work  
- Enrich dataset with **regional pricing and demand indicators**.  
- Test **Ensmble averaging** for better performance.  
- Deploy the solution as a **Streamlit** for practical use.  

---

## 🙏 Acknowledgement  
Thanks to **Kaggle** for the dataset and to the **open-source Python ecosystem** for libraries that made this project possible.  
