# 🛒 Amazon India Sales — Exploratory Data Analysis (EDA)

A business-focused EDA project on Amazon India product data, covering pricing, discounts, ratings, customer behaviour, product segmentation, and category-level performance analysis.

---

## 📌 Objective

Analyse Amazon India product listings to answer real business questions:

- Which products sell the best?
- Does offering a discount improve ratings?
- Which product categories perform strongest?
- How are customers rating products overall?
- Which products are hidden gems vs. risky bets?

---

## 📁 Dataset

| Property | Detail |
|---|---|
| File | `amazon.csv` |
| Domain | Amazon India product listings |
| Key Columns | `product_name`, `category`, `actual_price`, `discounted_price`, `discount_percentage`, `rating`, `rating_count` |

> ⚠️ The dataset is not committed to this repository. Place `amazon.csv` in the root directory before running the notebook.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| Pandas | Data loading, cleaning & manipulation |
| NumPy | Numerical operations |
| Matplotlib | Bar charts, scatter plots, histograms |
| Seaborn | Correlation heatmap |
| Jupyter Notebook | Interactive analysis environment |

---

## 📂 Project Structure

```
amazon-eda/
│
├── Amazon_sales_data.ipynb   # Main analysis notebook
├── amazon.csv                # Dataset (not included in repo)
└── README.md
```

---

## 🔍 Analysis Walkthrough

### 1. Data Loading & Type Conversion
- Loaded raw CSV and inspected shape, columns, and dtypes
- Cleaned messy string columns containing `₹`, `,`, and `%` symbols
- Safely converted price, rating, and discount fields to numeric using `pd.to_numeric(errors='coerce')`

### 2. Top Selling Products *(Q1)*
- Ranked products by `rating_count` (proxy for sales volume)
- Horizontal bar chart of top 10 products
- **Finding:** Amazon Basics HDMI Cable (3 ft) is the best-selling product; 3 of the top 10 are HDMI cables

### 3. Discount vs. Rating *(Q2)*
- Scatter plot of `discount_percentage` vs. `rating`
- **Finding:** Discounts have almost no effect on rating; quality drives customer satisfaction, not price cuts
- At very high discounts (60–80%) a few outliers drop below 3.0 — potentially lower-quality clearance items

### 4. Category Performance *(Q3)*
- Grouped by `main_category` (extracted from nested pipe-separated category strings)
- Compared categories by total review volume
- **Finding:** Accessories (USB cables, HDMI cables, headphones) dominate over primary devices like smartphones

### 5. Customer Behaviour *(Q4)*
- Histogram of `rating` distribution — peak at 4.0–4.25, very few below 3.0
- Histogram of `rating_count` — power-law distribution; a tiny set of products capture the vast majority of reviews

### 6. Product Segmentation
Products classified into four segments using `rating` and `rating_count`:

| Segment | Rule | Business Meaning |
|---|---|---|
| 🟢 Top Performer | rating ≥ 4 AND reviews > 1,000 | Promote & invest |
| 💎 Hidden Gem | rating ≥ 4 AND reviews ≤ 1,000 | Push visibility |
| ⚠️ Risky Product | rating < 4 AND reviews > 1,000 | Review or delist |
| 🔴 Low Performer | rating < 4 AND reviews ≤ 1,000 | Deprioritise |

### 7. Segmentation by Category
- Stacked horizontal bar chart for top 10 categories
- Electronics has the highest share of Risky Products — popular but underdelivering on quality

### 8. Correlation Heatmap
- Computed correlations between `rating`, `rating_count`, `discount_percentage`, `actual_price`, `discounted_price`
- Key result: `actual_price` ↔ `discounted_price` = near perfect (expected); `discount_percentage` ↔ `rating` = −0.16 (weak negative)

---

## 💡 Key Business Findings

- **HDMI cables and USB cables** are the highest-volume products — stock them heavily.
- **Discounts do not improve ratings.** Customers rate based on quality, not price cuts.
- **~62% of products are Top Performers**, indicating a generally strong catalog.
- **~15% are Risky Products** — high review count but poor ratings. These are the biggest reputational risk.
- **~13% are Hidden Gems** — quality products with low visibility. Targeted promotion could convert these into top sellers.
- **Price has almost no correlation with rating** — expensive products are not inherently rated better.
- Review distribution follows a **power law** — a small number of hero products drive the majority of engagement.

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/your-username/amazon-eda.git
cd amazon-eda

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# 3. Add the dataset to the project root
# (Place amazon.csv here)

# 4. Launch Jupyter
jupyter notebook Amazon_sales_data.ipynb
```

---

## 🚀 Next Steps

- Handle remaining null values across all columns
- Build a **price recommendation model** using regression
- Create a **Streamlit dashboard** for interactive segment filtering
- Extend segmentation logic using clustering (K-Means)

---

## 👤 Author

**Akash**  
Aspiring Machine Learning Engineer | Banking & Finance Domain  
[LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)
