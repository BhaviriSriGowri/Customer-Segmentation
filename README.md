# Customer Segmentation Using RFMI Analysis and K-Means Clustering

## 📌 Introduction
Customer segmentation is a powerful technique used to group customers based on their purchasing behavior.  
This project applies RFMI (Recency, Frequency, Monetary, Interval) analysis combined with K-Means clustering to segment customers using transactional retail data.

---

## 📊 Dataset Description
The dataset contains transactions from a UK-based online retail company between **01/12/2010 and 09/12/2011**.  
The company sells unique all-occasion gifts, and many customers are wholesalers.

### Attributes:
- InvoiceNo: Unique invoice number (starting with 'C' indicates cancellation)
- StockCode: Product code
- Description: Product name
- Quantity: Quantity purchased
- InvoiceDate: Date and time of transaction
- UnitPrice: Price per unit
- CustomerID: Unique customer identifier
- Country: Customer’s country

---

## 🔍 Data Understanding
Initial data inspection was performed to:
- Identify missing values
- Detect noise and invalid transactions
- Understand transaction patterns and structure

---

## 🧹 Data Pre-processing
The following preprocessing steps were applied:
- Removed null CustomerID values
- Removed cancelled transactions
- Removed negative quantities and prices
- Converted InvoiceDate to datetime format
- Created transaction value (Quantity × UnitPrice)

---

## 📐 RFMI Metric Calculation
For each customer, the following metrics were calculated:

- **Recency:** Days since the customer’s last purchase
- **Frequency:** Number of transactions made by the customer
- **Monetary:** Total amount spent by the customer
- **Interval:** Average time gap between consecutive purchases

---

## 📊 RFMI Quartile Scoring
Customers were scored using quartile-based segmentation:

- Recency Score (1–4)
- Frequency Score (1–4)
- Monetary Score (1–4)
- Interval Score (1–4)

## K-Means Clustering on RFMI Values
🔹 Determining Optimal Clusters

Two methods were used:

Elbow Method

Silhouette Method

The optimal number of clusters was selected by comparing both methods.

## 📊 Customer Segmentation Visualizations (2D)

The following scatter plots were generated:

Frequency vs Monetary

Recency vs Frequency

Recency vs Monetary

Interval vs Monetary

Recency vs Interval

Frequency vs Interval

These plots reveal behavioral relationships between customers.

## 🧠 PCA & 3D Visualization
Why 3D Visualization?

3D plots help visualize complex relationships among three variables simultaneously and improve cluster interpretation.

3D Scatter Plots:

Frequency – Interval – Monetary (colored by K-Means cluster)

Recency – Frequency – Monetary (colored by K-Means cluster)

Recency – Interval – Monetary (colored by K-Means cluster)

## ✅ Results & Insights

Identified loyal high-spending customers

Detected inactive and churn-risk customers

Revealed purchase consistency and spending behavior

Enabled actionable customer grouping for marketing strategies

## 🧾 Conclusion

By combining RFMI analysis with K-Means clustering and advanced visualizations, this project provides a clear understanding of customer behavior.
The insights can help businesses improve customer retention, target marketing campaigns, and optimize customer value.
