# 🧪 A/B Test Analysis

A Python-based project focused on the analysis and prioritization of hypotheses, and the evaluation of A/B test results for an e-commerce platform. The goal is to identify the most effective business ideas and assess the impact of implemented changes on revenue and user behavior.

---

## 🎯 Project Overview

This project consists of two main parts:

* **Hypothesis Prioritization:** Using the **ICE** and **RICE** frameworks to identify which hypotheses have the greatest potential impact on the business.  
  - **ICE:** Impact, Confidence, and Ease  
  - **RICE:** Reach, Impact, Confidence, and Effort

* **A/B Test Analysis:** Evaluating test results to determine whether changes implemented in version B of a website or product significantly improved key business metrics compared to version A.

---

## 🧩 Problem it Solves

Companies often implement new features without clear evidence of their real impact. This project provides a data-driven approach to:

* **Prioritize hypotheses** based on potential value and reach.  
* **Detect anomalies and outliers** in test results to ensure reliability.  
* **Evaluate conversion rate and revenue differences** between control and experimental groups.  
* **Support data-based decisions** for improving the user experience and business growth.

---

## 🛠️ Technologies Used

* 🐍 **Python**
* 📊 **Pandas** — for data preprocessing, aggregation, and analysis
* 📈 **Matplotlib & Seaborn** — for visualizing test results and distributions
* 🧮 **NumPy & SciPy** — for statistical testing (U-test, significance levels)
* 📘 **Jupyter Notebook** — for step-by-step analysis and reporting

---

## 📊 Key Visuals

* **ICE vs RICE comparison:** Bar charts comparing prioritization scores.  
* **Cumulative Revenue per Group:** Line charts showing A/B performance over time.  
* **Average Order Value & Conversion Rate:** Comparative visualizations between groups A and B.  
* **Outlier Detection:** Visual and numerical identification of anomalies affecting test reliability.  
* **Statistical Test Results:** U-test outcomes indicating significance between groups.

---

## 📈 Key Insights

* The **RICE** method is more suitable for products with a large user base, as it includes **reach**.  
* Outlier analysis revealed that a **large purchase** on day 19 skewed group B’s revenue results.  
* After removing anomalies, **differences between groups were not statistically significant**, suggesting no strong reason to prefer group B over group A.

---

## 🧠 Conclusion

This analysis highlights the importance of using structured prioritization methods (ICE/RICE) and rigorous statistical testing before implementing product changes.  
It ensures that **business decisions are backed by data** rather than assumptions, helping companies allocate resources efficiently and focus on high-impact initiatives.
