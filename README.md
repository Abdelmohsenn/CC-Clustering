# Customer Segmentation for Credit Card Users  

## 📌 Project Overview  

This project applies **unsupervised machine learning techniques** to segment credit card customers based on their usage patterns, balances, and transactional behaviors.  

By grouping customers into distinct profiles, financial institutions can:  

- Design **personalized marketing campaigns**  
- Manage **credit risk** more effectively  
- Optimize **profitability and retention strategies**  

---

## 📊 Dataset Description  

- **Size:** 8,950 unique customers  
- **Features:** 17 numerical behavioral features  
- **Note:** Categorical variable `CUST_ID` was dropped  

---

## ⚙️ Methodology  

### 1️⃣ Data Preprocessing  

**Handling Missing Values**  
- Median imputation for `CREDIT_LIMIT`  
- Filled missing `MINIMUM_PAYMENTS` using:  

\[
\text{MINIMUM\_PAYMENTS} = 0.05 \times \text{BALANCE}
\]

**Skewness Correction**  
- Applied logarithmic transformation to highly right-skewed monetary features  
  (e.g., Purchases, Cash Advance, Balance)  
- Goal: Compress extreme outliers and stabilize variance  

**Scaling**  
- Applied `StandardScaler` to non-transformed features  
- Ensured uniform feature scale before clustering  

**Dimensionality Reduction**  
- Used **PCA (8 components)**  
- Preserved **95% of total variance**  
- Eliminated collinearity without manually dropping features  

---

### 2️⃣ Modeling & Evaluation  

**Algorithm Used:**  
- K-Means Clustering  
- GMM was tested but K-Means yielded cleaner cluster boundaries  

**Optimal Number of Clusters (K = 7)**  
Determined via majority vote across three evaluation metrics:

- **Elbow Method:** K = 5  
- **Silhouette Score:** K = 7 (Score: 0.4317)  
- **Davies-Bouldin Index:** K = 5 (Score: 0.9263)  

**Final Decision:** K = 7  

**Visualization:**  
- Applied t-SNE on PCA-reduced data  
- Confirmed clear separation of the 7 clusters  

---

## 👥 Customer Profiles (K = 7)  

### 🔹 Cluster 0 — Installments Planners (1,893)  
Disciplined shoppers primarily using installment purchases.  
Maintain zero balances and consistently pay in full.  

### 🔹 Cluster 1 — Cash-Reliant Customers (2,069)  
High reliance on cash advances, no retail purchases, and carry high balances.  
⚠️ High credit risk segment.  

### 🔹 Cluster 2 — Big-Ticket Shoppers (1,156)  
Make large one-off purchases, avoid cash advances, and pay balances efficiently.  

### 🔹 Cluster 3 — Balance-Carrying Shoppers (792)  
Mix of purchases and cash advances.  
Consistently carry revolving debt month-to-month.  

### 🔹 Cluster 4 — Minimum-Payment Borrowers (476)  
Heavy installment and cash advance usage.  
Only pay the minimum required.  
⚠️ Potential financial stress segment.  

### 🔹 Cluster 5 — Premium Everyday Spenders (1,622)  
Highly profitable customers.  
Frequent purchase activity, zero cash advances, and pay in full.  

### 🔹 Cluster 6 — Maximum Utilization Users (942)  
Maximize purchases, installments, cash advances, and credit limits.  
Rarely pay balances in full.  

---

## 💼 Business Insights & Recommendations  

### 🎯 Targeted Marketing  
- Move away from generic campaigns  
- Offer premium loyalty perks to **Everyday Spenders**  
- Introduce Buy-Now-Pay-Later transitions for **Big-Ticket Shoppers**  

### 🛑 Risk Mitigation  
- Limit credit line increases for **Cash-Reliant** and **Minimum-Payment** segments  
- Offer financial counseling and structured repayment plans  

### 🤝 Strategic Partnerships  
- Collaborate with retail brands  
- Provide 0% interest promotions  
- Keep **Installment Planners** highly engaged  

---

## 🚀 Conclusion  

This segmentation framework transforms raw behavioral data into actionable business intelligence.  

By aligning marketing, risk, and product strategies with behavioral clusters, financial institutions can achieve:  

- Higher profitability  
- Lower default rates  
- Improved customer lifetime value  
