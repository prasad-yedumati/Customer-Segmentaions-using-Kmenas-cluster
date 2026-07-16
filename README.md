# Customer-Segmentaions-using-Kmenas-cluster

- Customer Churn Prediction Project
- Built ML model to predict customer churn using K-Means Clustering model and WCSS-With in a Clusters Sum of Squres
- Performed data preprocessing, feature encoding, and scaling
- Achieved ∼85% accuracy
- Deployed model using Streamlit for real-time prediction

# 🛍️ Customer Segmentation using K-Means Clustering

> *"You can't market to everyone the same way — segmentation is how you turn a crowd back into people."*

A machine learning project that segments mall customers into distinct behavioral groups using **K-Means Clustering**, based on their **Annual Income** and **Spending Score**. This helps businesses design targeted marketing strategies instead of a one-size-fits-all approach.

---

## 📊 Dataset

**File:** [`Mall_Customers.csv`](./Mall_Customers.csv)
**Source:** Classic "Mall Customer Segmentation Data" (200 records)

| Column | Description |
|---|---|
| `CustomerID` | Unique customer identifier |
| `Gender` | Male / Female |
| `Age` | Customer's age |
| `Annual Income (k$)` | Annual income in thousands of dollars |
| `Spending Score (1-100)` | Score assigned based on customer spending behavior |

No missing values — the dataset is clean and ready for clustering out of the box.

---

## 🎯 Objective

Group the 200 mall customers into meaningful segments so a business can:
- Identify high-value customers worth targeted promotions
- Spot low-engagement segments that need re-activation campaigns
- Personalize marketing spend instead of treating all customers the same

---

## 🧠 Methodology

1. **Load & inspect** the dataset (no missing values, clean numeric fields)
2. **Feature selection** — `Annual Income` and `Spending Score` (the two variables that most directly capture purchasing behavior)
3. **Scale features** using `StandardScaler` so income and score contribute equally to distance calculations
4. **Find optimal k** using:
   - **Elbow Method** (inertia / within-cluster sum of squares)
   - **Silhouette Score** (cluster separation quality)
5. **Fit K-Means** with the chosen `k`
6. **Visualize** clusters and centroids
7. **Label clusters** into human-readable business segments
8. **Export** results as CSV for downstream use (dashboards, CRM tagging, etc.)

---

## 📈 Results

The Elbow Method and Silhouette Score both point to **k = 5**, achieving a silhouette score of **0.555** — a strong, well-separated clustering result.

![Elbow and Silhouette](./elbow_silhouette.png)

### Customer Segments (Income vs Spending Score)

![Cluster Plot](./cluster_income_vs_spending.png)

| Cluster | Avg Age | Avg Income (k$) | Avg Spending Score | Segment |
|---|---|---|---|---|
| 0 | 42.7 | 55.3 | 49.5 | 🟡 Mid Income, Mid Spenders (Standard) |
| 1 | 32.7 | 86.5 | 82.1 | 🟢 High Income, High Spenders (Target) |
| 2 | 25.3 | 25.7 | 79.4 | 🔵 Low Income, High Spenders (Impulsive) |
| 3 | 41.1 | 88.2 | 17.1 | 🟠 High Income, Low Spenders (Careful) |
| 4 | 45.2 | 26.3 | 20.9 | 🔴 Low Income, Low Spenders (Budget) |

### Business Interpretation

- **🟢 Target:** High income + high spending → prime candidates for loyalty programs and premium offers.
- **🟠 Careful:** High income but low spending → potential to unlock with the right incentives.
- **🔵 Impulsive:** Lower income but high spending → engaged, price-sensitive; good for value bundles.
- **🔴 Budget:** Low income + low spending → lowest marketing priority.
- **🟡 Standard:** Balanced, mainstream customer base → general campaigns work well here.

---

## 🗂️ Project Structure

```
customer-segmentation-kmeans/
│
├── Mall_Customers.csv                     # Raw dataset
├── customer_segmentation.py               # Full clustering pipeline
├── mall_customers_with_segments.csv       # Output: customers + cluster labels
├── cluster_summary.csv                    # Output: per-cluster averages & labels
├── elbow_silhouette.png                   # Elbow + silhouette diagnostic plots
├── cluster_income_vs_spending.png         # Main segmentation visualization
├── cluster_age_vs_spending.png            # Alternate view (Age vs Spending)
└── README.md
```

---

## ⚙️ Installation & Usage

1. **Clone the repository**
```bash
git clone https://github.com/your-username/customer-segmentation-kmeans.git
cd customer-segmentation-kmeans
```

2. **Install dependencies**
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

3. **Run the pipeline**
```bash
python customer_segmentation.py
```

This regenerates all CSV outputs and plots from the raw dataset.

---

## 🛠️ Tech Stack

- **Python 3.10+**
- **pandas / numpy** — data handling
- **scikit-learn** — `StandardScaler`, `KMeans`, `silhouette_score`
- **matplotlib / seaborn** — visualization

---

## 🔮 Future Enhancements

- [ ] Add `Age` and `Gender` as clustering features for richer segments (3D/categorical clustering)
- [ ] Try alternative algorithms (DBSCAN, Hierarchical Clustering) for comparison
- [ ] Build an interactive dashboard (Streamlit/Plotly) for business users
- [ ] Add PCA for dimensionality reduction and 2D projection of higher-dimensional clusters
- [ ] Automate cluster labeling with dynamic thresholds instead of fixed rules

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

⭐ **If you found this project useful, consider giving it a star on GitHub!**
