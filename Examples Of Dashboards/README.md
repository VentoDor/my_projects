# Game Analytics Dashboard2 (Tableau)

## 📌 Overview
This project presents an exploratory dashboard analyzing player behavior in a mobile game.  
The goal is to understand engagement patterns, retention, and differences between user segments.

---

## 🎯 Objectives
- Analyze player retention (Day 1 and Day 7)  
- Compare behavior across user segments (low, medium, high activity)  
- Evaluate engagement through number of game rounds  
- Identify differences between product versions (gate_30 vs gate_40)  

---

## 📊 Dashboard Highlights

### Key Metrics
- **Retention Day 1**: 0.4459  
- **Retention Day 7**: 0.1870  
- **Average Game Rounds**: 51.92  

---

### Segmentation Analysis
Users are grouped into segments based on activity level:
- **Low**
- **Medium**
- **High**

Insights:
- High activity users show significantly higher retention  
- Low segment has rapid drop-off after Day 1  

---

### Retention Analysis
- Clear retention gap between segments  
- Day 7 retention drops significantly across all groups  
- Indicates potential onboarding or early engagement issues  

---

### Engagement (Game Rounds)
- Distribution is highly skewed (long tail)  
- Most users play a small number of rounds  
- Small group of highly engaged users drives overall activity  

---

### Product Comparison
- Comparison between **gate_30** and **gate_40** versions  
- Differences suggest potential impact of game design changes on engagement  

---

## 📁 Data Description
The dataset includes:
- User activity (game rounds)
- Segment classification
- Retention metrics (Day 1, Day 7)
- Product version (gate_30 / gate_40)

---

## 🛠️ Tools
- Tableau Public (dashboard creation and visualization)

---

## 📎 Dashboard
[View Dashboard on Tableau Public](https://public.tableau.com/views/Game_dashboard_17748295908550/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

---

## ⚠️ Limitations
- Dataset is limited and may not reflect real production scale  
- No cohort or funnel analysis included  
- Segmentation logic is simplified  

---

## 🚀 Next Steps
- Add cohort retention analysis  
- Analyze funnels (install → engagement → retention)  
- Investigate causes of early churn  
- Apply A/B testing framework for feature evaluation  
