 🛒 Analysis of E-Commerce Platform (Superstore Sales)
Analysis of supermarket sales using Python, Power BI, Tableau &amp; PowerPoint

## 📌 Project Overview

This project performs a comprehensive **Sales Analysis of an E-Commerce Superstore** using real-world data sourced from Kaggle. The goal is to help sellers automate their **sales estimation process**, optimize inventory management, and maximize profitability by identifying key trends across products, regions, and customer segments.

> 📍 *Academic Project — Big Data Analytics (BDAT1011)*
> 👤 *Om BharatKumar Patel*

---

## 🎯 Objectives

- Forecast monthly sales to support smarter inventory decisions
- Identify top-performing and loss-making product categories
- Analyze regional sales distribution and profit trends
- Build a predictive regression model to estimate future sales
- Deliver interactive dashboards in Power BI and Tableau

---

## 🗂️ Repository Structure

```
📦 supermarket-sales-analysis/
├── 📓 Analysis_of_Ecomercs_Platfrom.ipynb   # Python analysis & ML model
├── 📊 Analysis_of_Ecomercs_Platfrom.pbix    # Power BI Dashboard
├── 📈 Analysis_of_Ecomercs_Platfrom.twb     # Tableau Workbook
├── 📑 Analysis_of_Ecomercs_Platfrom.pptx    # Final Presentation (49 slides)
└── 📄 README.md
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Python (Jupyter Notebook)** | Data cleaning, EDA, correlation analysis, ML model |
| **Power BI** | Interactive sales & profit dashboards |
| **Tableau** | Visual data exploration and regional analysis |
| **Scikit-learn** | Random Forest Regression model |
| **Pandas / NumPy** | Data manipulation |
| **Seaborn / Matplotlib** | Data visualization |

---

## 📊 Key Findings & Insights

### 💰 Sales & Profit
- **Total Sales:** $2.3M | **Total Profit:** $286.4K | **Profit Margin:** ~12.47%
- Sales peak in **September, November, and December** — ideal for stocking high-demand products
- Lowest sales in **January, February, and April** — slow-moving inventory should be reduced

### 🏆 Top Performing Categories
- **Technology** contributes ~50% of total profits
- **Phones** and **Chairs** are the highest-selling subcategories
- **Copiers** and **Phones** generate maximum profit

### 📉 Loss-Making Products
- **Tables** incur the highest loss (-$17,725)
- **Bookcases** and **Supplies** also contribute to losses
- Most losses originate from the **Furniture** category

### 🌍 Regional Insights
- **West region** has the highest shipments across all categories
- **California** and **New York** are the most profitable states
- **Texas, Colorado, Florida, and Arizona** are loss-dense states

### 👥 Customer Segments
- **Consumer** segment: 5,191 orders (largest)
- **Corporate** segment: 3,020 orders
- **Home Office** segment: least orders

---

## 🤖 Machine Learning Model

**Algorithm:** Random Forest Regressor

- **Features used:** Year, Quantity, Discount, Profit
- **Target:** Sales
- **Train/Test Split:** 67% / 33%
- **Model Accuracy (R² Score):** ~70%

The model reveals a **positive correlation between Sales and Profit** and a **negative correlation between Discount and Profit**.

---

## 📈 Dashboards Preview

### Power BI Dashboard
- Monthly and daily sales trends
- Profit by category and sub-category
- KPI cards for total sales, profit, and margin

### Tableau Dashboard
- Regional shipment distribution
- Customer segment breakdown
- Category and sub-category sales comparisons

> 📂 Open `.pbix` file in **Microsoft Power BI Desktop** and `.twb` file in **Tableau Desktop** to explore interactive dashboards.

---

## 🚀 How to Run the Python Notebook

1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/supermarket-sales-analysis.git
   ```

2. Install required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```

3. Open the notebook:
   ```bash
   jupyter notebook Analysis_of_Ecomercs_Platfrom.ipynb
   ```

4. Place the `supermarket.csv` dataset in the same folder and run all cells.

---

## 📋 Project Lifecycle

This project followed a structured **SDLC approach**:

`Initiation` → `Requirements` → `Design` → `Development` → `Testing` → `Release`

- ✅ Project Charter approved by client
- ✅ Dashboards verified by client
- ✅ Regression model validated (~70% accuracy)
- ✅ Final presentation delivered

---

## 📬 Contact

**Om BharatKumar Patel**

> ⭐ *If you found this project helpful, consider giving it a star!*

