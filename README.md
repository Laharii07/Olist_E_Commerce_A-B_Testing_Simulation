# 🧪 A/B Testing Simulation on Pricing Strategy

### Using Olist E-commerce Dataset

---

## 📌 Project Overview

In real-world product and business environments, companies rely heavily on **A/B testing** to make data-driven decisions.

This project simulates an A/B test using the **Brazilian E-commerce Public Dataset (Olist)** to evaluate the impact of **pricing strategy on conversion rates**.

Since the dataset is observational (not experimental), we designed a **proxy-based A/B testing framework** to replicate real-world experimentation.

---

## 🗂️ About the Olist Dataset

The **Olist dataset** contains real-world e-commerce data from Brazil, including:

* 🛒 Orders and order status
* 💰 Product pricing and payments
* 🚚 Delivery timelines
* 👥 Customer and seller information

This dataset is widely used for:

* Data analysis
* Business intelligence
* Machine learning projects

---

## 🎯 Business Problem

**Does lower pricing lead to higher conversion rates?**

Companies often struggle to decide:

* Should we reduce prices to increase conversions?
* Or maintain premium pricing for higher margins?

This project aims to answer that using data.

---

## 🧠 Approach & Methodology

### 🔹 A/B Test Simulation

We simulated two groups:

* **Group A (Low Price)** → price ≤ median
* **Group B (High Price)** → price > median

---

### 🔹 Conversion Definition

Since user visit data is not available, we define:

👉 **Conversion = Order Delivered Successfully**

* Delivered → 1
* Others → 0

---

### 🔹 Statistical Testing

We used:

* **Independent T-Test**
* **P-value analysis**
* **Confidence Intervals**

To determine whether the difference is statistically significant.

---

## 📊 Results

### 🔹 Conversion Rates

| Group          | Conversion Rate |
| -------------- | --------------- |
| A (Low Price)  | 98.00%          |
| B (High Price) | 97.64%          |

---

### 🔹 Key Metrics

* **Absolute Improvement:**
  👉 **+0.36 percentage points**

* **Relative Improvement:**
  👉 **~0.37% increase in conversion**

---

### 🔹 Statistical Test

* **T-Statistic:** 4.16
* **P-Value:** 0.000031

✅ Result: **Statistically Significant**

---

### 🔹 Confidence Intervals

* Group A: ±0.00115
* Group B: ±0.00125

---

## 💡 Business Insights

* Lower pricing **significantly improves conversion rates**
* Even a small % increase in conversion can lead to **large revenue impact at scale**
* Indicates **price sensitivity among customers**

👉 **Recommendation:**
Use **discount pricing strategically** to boost conversions, especially in competitive categories.

---

1. 📊 **Bar Chart of Conversion Rates**
<img width="790" height="532" alt="image" src="https://github.com/user-attachments/assets/87e33b4b-9e48-4207-96fc-23fbceac0dd9" />

2. 📈 **Group Distribution (Low vs High Price)**
   <img width="906" height="231" alt="image" src="https://github.com/user-attachments/assets/2bd28b96-d980-4979-b967-fa41e815569f" />
   
3. 🧪 **T-test Output Screenshot**
   <img width="907" height="69" alt="image" src="https://github.com/user-attachments/assets/92475898-fcb6-4f6c-9595-7f7f8f51fb51" />

4. **Business Interpretation**
   <img width="960" height="107" alt="image" src="https://github.com/user-attachments/assets/416a8640-1b4c-472d-8cac-64b2c86b29c6" />

5. 📉 **Delivery time or segmentation analysis**
   <img width="820" height="97" alt="image" src="https://github.com/user-attachments/assets/813d0e24-779f-4a65-8d51-6ed1db4dc145" />

---

## 📉 Effectiveness (Business Impact Framing)

Even though improvement is **0.36%**, in real-world scale:

* If 1,000,000 orders →
  👉 **+3,600 additional successful deliveries**

* If avg order value = ₹2,000 →
  👉 **₹72,00,000 additional revenue impact**

---

## ⚠️ Limitations

* ❌ Not a real randomized A/B test

* ❌ No user-level exposure data (no visitors/impressions)

* ❌ Potential confounding factors:

  * Product category
  * Seller reputation
  * Delivery experience

* ❌ High baseline conversion (~97%) reduces visible impact

---

## 🚧 Drawbacks of Approach

* Uses **proxy metric instead of true conversion funnel**
* Price may correlate with:

  * Product quality
  * Brand perception

👉 So causation is not guaranteed

---

## 🔮 Future Improvements

* ✅ Logistic Regression for conversion prediction

* ✅ Uplift Modeling (true treatment effect)

* ✅ Bayesian A/B Testing

* ✅ Segmentation:

  * By state
  * By product category
  * By payment type

* ✅ Build dashboard (Power BI / Tableau)

---

## 🏆 Key Takeaways

* Demonstrated **end-to-end A/B testing workflow**
* Applied **statistical hypothesis testing on real-world data**
* Translated results into **business decisions**

---

## 💼 Resume Highlight

> Simulated A/B testing on pricing strategy using Olist dataset, identifying a statistically significant 0.36% increase in conversion for lower-priced products (p < 0.05), and translating findings into actionable pricing recommendations.

---

## 🔗 Tech Stack

* Python (Pandas, NumPy)
* SciPy (Statistical Testing)
* Seaborn / Matplotlib (Visualization)

---

## 🙌 Final Note

This project bridges the gap between:

👉 **Data Analysis → Business Impact → Decision Making**

---

⭐ If you found this useful, feel free to star the repo!
