# E-commerce Customer Segmentation

## 📌 Project Overview

This project focuses on segmenting e-commerce customers based on their purchasing behavior using RFM (Recency, Frequency, Monetary) analysis and unsupervised machine learning techniques.

The dataset contains 10,000+ customer transaction records.

## 🎯 Objectives

- Analyze customer purchasing behavior.
- Perform RFM analysis.
- Segment customers based on their behavior.
- Compare different clustering techniques.
- Identify high-value, loyal, regular, and at-risk customers.
- Visualize customer segments using PCA.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## 🔍 Methodology

### 1. Data Cleaning
- Handle missing values.
- Remove duplicate records.
- Remove invalid transactions.
- Convert transaction dates.
- Calculate total transaction amount.

### 2. RFM Analysis

Three important customer metrics were calculated:

- **Recency:** How recently a customer purchased.
- **Frequency:** How frequently a customer purchased.
- **Monetary:** How much a customer spent.

### 3. Data Preprocessing

- Outlier handling
- Log transformation
- Feature scaling using StandardScaler

### 4. Clustering

The following unsupervised learning algorithms were applied:

- K-Means Clustering
- Hierarchical Clustering
- DBSCAN

### 5. Cluster Evaluation

The following techniques were used:

- Elbow Method
- Silhouette Score

### 6. PCA

Principal Component Analysis (PCA) was used to reduce the RFM features to two dimensions for visualizing customer segments.

### 7. Cluster Profiling

Each cluster was analyzed using its average Recency, Frequency, and Monetary values to understand customer behavior and identify meaningful segments.

## 📊 Customer Segments

Potential customer segments include:

- VIP / Loyal Customers
- Regular Customers
- New Customers
- At-Risk Customers
- Inactive Customers

The final segment names depend on the characteristics of the generated clusters.

## 📁 Project Structure

```text
E-commerce-Customer-Segmentation/
│
├── E-commerce_Customer_Segmentation.ipynb
├── README.md
├── requirements.txt
└── .gitignore
