# LTV Prediction Using Cohort Analysis

## 📌 Overview
This project focuses on predicting annual user Lifetime Value (LTV) based on weekly cohort data.  
The goal is to estimate long-term revenue using early user behavior and cohort dynamics.

---

## 🎯 Objective
- Calculate actual user LTV  
- Build a predictive model for 1-year LTV  
- Compare predicted vs actual LTV curves  
- Evaluate model accuracy and limitations  

---

## 📂 Dataset Description
The dataset contains user-level transaction data:

- `user_id` — unique user identifier  
- `event_timestamp` — purchase timestamp  
- `first_purchase_time` — first purchase timestamp  
- `cohort_week` — cohort assignment (start of week)  
- `lifetime_weeks` — user lifetime in weeks  
- `product_id` — subscription identifier  

---

## 🛠️ Tools & Technologies
- Python (Pandas, NumPy)
- Google Colab
- Matplotlib / Seaborn (for visualization)

---

## 📊 Methodology

### 1. Cohort Analysis
- Group users into weekly cohorts  
- Calculate cumulative revenue per cohort over time  

### 2. LTV Calculation
- Compute actual LTV curves  
- Normalize revenue per user  

### 3. LTV Prediction
- Extrapolate LTV based on early cohort performance  
- Model long-term revenue trends  

### 4. Visualization
- Compare actual vs predicted LTV  
- Analyze divergence over time  

---

## 📈 Key Insights
- Early user behavior is a strong predictor of long-term value  
- LTV growth slows down after initial weeks  
- Prediction accuracy depends on cohort maturity  
- Short observation windows can lead to biased estimates  

---

## ⚠️ Limitations
- Limited observation window  
- No retention or churn modeling  
- Assumes consistent user behavior over time  

---

## ✅ Recommendations
- Use longer time horizons for more accurate LTV estimation  
- Incorporate retention and churn into the model  
- Segment users by acquisition channel or geography  
- Apply more advanced models (e.g., regression, survival analysis)  

---

## 📁 Project Structure
- `/data` — dataset  
- `/notebooks` — analysis and modeling  
- `/description` — results and interpretation  

---

## 🚀 Future Improvements
- Build cohort-based retention curves  
- Implement probabilistic LTV models  
- Automate prediction pipeline  
