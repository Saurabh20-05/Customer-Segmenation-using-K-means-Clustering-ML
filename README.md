# 🛍️ Customer Segmentation using K-Means Clustering

This project applies **K-Means Clustering**, an **unsupervised machine learning algorithm**, to segment mall customers into meaningful groups based on their **age**, **annual income**, and **spending behavior**.  
Customer segmentation helps businesses understand customer patterns and design **targeted marketing strategies**.

---

## 📘 Project Overview

- Unsupervised Machine Learning based **Clustering** project
- Groups customers based on similarity in purchasing behavior
- Uses **K-Means algorithm** for segmentation
- Helps businesses:
  - Identify high-value customers
  - Understand spending patterns
  - Improve customer engagement strategies

---

## 🗂️ Dataset Information

- **Dataset Name:** Mall Customers Dataset  
- **File Name:** `Mall_Customers.csv`  
- **Source:** Public Dataset (Kaggle)  
- **Type:** Structured Tabular Data  

### 📌 Dataset Description
- Each row represents a **customer**
- Each column represents a **customer attribute**

### 📊 Columns
- **CustomerID** → Unique customer identifier  
- **Gender** → Male / Female  
- **Age** → Age of the customer  
- **Annual Income (k$)** → Annual income in thousand dollars  
- **Spending Score (1–100)** → Customer spending behavior score  

---

## 🧠 Technologies Used

- Python 3.x  
- NumPy  
- Pandas  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## ⚙️ Project Workflow

1. Import required dependencies  
2. Load customer dataset into Pandas DataFrame  
3. Perform exploratory data analysis:
   - Dataset shape
   - Dataset information
   - Missing value check  
4. Encode categorical data (**Gender**)  
5. Select relevant features for clustering  
6. Scale features using **StandardScaler**  
7. Determine optimal number of clusters using:
   - **Elbow Method (WCSS)**  
8. Train **K-Means clustering model**  
9. Assign cluster labels to each customer  
10. Evaluate clustering using **Silhouette Score**  
11. Visualize clusters and centroids  
12. Interpret clusters using mean values  

---

## 🔍 Feature Selection

The following features are selected for clustering:

- **Age**
- **Annual Income (k$)**
- **Spending Score (1–100)**

These features effectively represent customer demographics and purchasing behavior.

---

## 📐 Feature Scaling

- Feature scaling is done using **StandardScaler**
- Ensures all features contribute equally to clustering
- Improves clustering accuracy and stability

---

## 📉 Choosing Optimal Number of Clusters (Elbow Method)

- WCSS (Within-Cluster Sum of Squares) is calculated for different values of K
- The elbow point is observed at **K = 5**
- Final model is trained with **5 clusters**

---

## 🤖 Model Training

- **Algorithm:** K-Means Clustering  
- **Number of Clusters:** 5  
- **Initialization Method:** k-means++  
- **Random State:** 42  

---

## 📊 Model Evaluation

### ✅ Silhouette Score

- Measures the quality of clustering
- Higher value indicates better-defined clusters

---

## 📈 Cluster Visualization

- Clusters are visualized using:
  - **Annual Income (Scaled)**
  - **Spending Score (Scaled)**
- Each color represents a unique customer segment
- Black points indicate cluster centroids

---

## 🧩 Cluster Interpretation

- Mean values of features are calculated for each cluster
- Helps identify:
  - High-income high-spending customers
  - Low-income low-spending customers
  - Moderate income balanced spenders
- Useful for personalized marketing and business decisions

---

## 🚫 Important Note

- ❌ This project does **NOT include prediction**
- ❌ No target variable is used
- ✔️ This is a **pure clustering and analysis project**
- ✔️ Suitable for exploratory data analysis and segmentation

---

## 👨‍💻 Author

**Developed by Saurabh**

---

## ⭐ Support

If you found this project useful:

- ⭐ Star the repository  
- 🍴 Fork the project  
- 📢 Share with others  

Happy Learning & Happy Coding 🚀
