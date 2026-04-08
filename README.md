# 🧬 Breast Cancer Clustering Analysis

## 📌 Project Overview
This project applies unsupervised machine learning techniques to the Wisconsin Breast Cancer dataset to identify natural groupings and patterns within the data. The goal is to effectively separate distinct characteristics without relying on predefined labels, demonstrating the power of clustering algorithms in medical data analysis.

## 🚀 Technologies & Frameworks
* **Language:** Python
* **Data Processing & Analysis:** Pandas, NumPy
* **Machine Learning (Clustering):** Scikit-Learn (K-Means, DBSCAN)
* **Data Visualization:** Matplotlib, Seaborn

## 🧠 Methodologies Applied
* **K-Means Clustering:** Partitioned the dataset into distinct clusters. The optimal number of clusters was determined using the **Elbow Method**.
* **DBSCAN:** A density-based clustering algorithm used to identify clusters of arbitrary shape and detect potential outliers effectively.
* **Evaluation:** The quality and separation of the resulting clusters were rigorously evaluated using the **Silhouette Score**.

## 📊 Results & Insights
The K-Means algorithm effectively partitioned the dataset into 2 distinct clusters, aligning naturally with the benign and malignant characteristics of the tumors. The model's validity was confirmed using the Silhouette Score, indicating well-defined and separated clusters. Additionally, DBSCAN provided valuable insights by identifying potential noise and outliers within the complex dataset structure.

## ⚙️ How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/Aleynasimsek/breast-cancer-clustering.git](https://github.com/Aleynasimsek/breast-cancer-clustering.git)
