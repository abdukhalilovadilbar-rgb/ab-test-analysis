# A/B Test Analysis: Evaluating a New Website Header

## 📌 Project Overview
This project simulates a full A/B test workflow for a hypothetical e-commerce company.  
The goal is to determine whether a **new website header design** leads to a statistically significant increase in **click-through rate (CTR)** compared to the old design.

---

## 🔬 Key Steps & Insights
1. **Experimental Design** – Conducted a power analysis to determine the required sample size before running the test.  
2. **Data Simulation** – Created synthetic data for **10,000 users**, split evenly between control (old header) and treatment (new header).  
3. **Exploratory Data Analysis (EDA)** – Checked group balance and calculated summary statistics.  
4. **Hypothesis Testing** – Performed a **Z-test for two proportions**.  
5. **Result Interpretation** – Rejected the null hypothesis (p < 0.05), concluding the new header improves CTR.  
6. **Business Conclusion** – Calculated a **95% confidence interval** showing the improvement is between **1.07% and 3.93%**.

---

## 🛠️ Tools Used
- **Python**: Pandas, NumPy, StatsModels, SciPy  
- **Visualization**: Matplotlib, Seaborn  
- **Statistical Testing**: Z-test for proportions  
- **Environment**: Jupyter Notebook  

---

## 📊 Results
- The new header shows a **statistically significant improvement** in user engagement.  
- Recommendation: **Roll out the new header design**, as the CTR uplift is both statistically and practically meaningful.  

---

## 🚀 How to Run
1. Clone this repository:  
   ```bash
   git clone https://github.com/abdukhalilovadilbar-rgb/ab-test-analysis.git
