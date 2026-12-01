# E-Commerce Sales & Customer Analytics (Python & Power BI)

## Project Overview
An end-to-end data analytics project analyzing e-commerce revenue, product performance, and customer purchasing behavior across India. **Python (Pandas)** was used for ETL and data preprocessing, followed by **Power BI** for relational star-schema modeling, DAX calculations, and interactive dashboard reporting.

---

## Tech Stack
* **Data Cleaning & Preprocessing:** Python, Pandas, Google Colab
* **Data Modeling & Visualization:** Power BI Desktop, Power Query, DAX

---

## Data Pipeline & Cleaning (Python / Pandas)
Three raw datasets were cleaned sequentially (**Customers → Products → Orders**) to ensure referential integrity:

1. **Customers (`customers.ipynb`):**
   * Removed 12 duplicate rows, retaining **976 unique customers** across 11 fields.
   * Parsed mixed `BirthDate` formats into `datetime64` and imputed 3 missing `Age` values from birthdates.
2. **Products (`products.ipynb`):**
   * Validated **180 unique SKUs** across 8 categories.
   * Standardized inconsistent brand casing using `.str.title()`, consolidating 143 raw brand entries into **119 clean brands**.
3. **Orders (`orders.ipynb`):**
   * Removed 6 duplicate rows, retaining **24,566 unique orders** across 16 fields.
   * Converted `OrderDate` to `datetime64` (`%d-%m-%Y`) and verified zero nulls and valid order quantities.

---

## Data Model & DAX Measures
* **Star Schema:** Connected the central `orders` fact table (`1:*`) to `customers`, `products`, and a custom 365-day `DateTable`.
* **Key Measures & Columns:** `Total Revenue`, `Total Orders`, `Total Quantity`, `Average Order Value`, `Total Discount`, `Avg Customer Spend`, `Average Product Rating`, and `Age Group` segmentation.

---

## Dashboard Pages & Key Insights

### 1. Sales Overview
* **Total Revenue:** ₹808.95M (95.81% order completion rate; 3.42% cancelled) across **24,566 orders** and **₹34,311.05 AOV**.
* **Seasonality:** Revenue peaks in **August (₹87M)** and **January (₹86M)**, dipping in **March (₹45M)**.
* **Regional & Payment Drivers:** **Maharashtra (₹107M)** and **Karnataka (₹77M)** lead state revenue; **UPI (₹329M)** is the dominant payment method.

### 2. Product Analysis
* **Category Dominance:** **Electronics** generates **85%+ of total revenue (₹690.38M)**, led by **Laptops (₹299M)** and **Smartphones (₹197M)**.
* **Top Brands:** **Apple (₹157M)** leads brand sales, more than doubling runner-up **Samsung (₹77M)**.

### 3. Customer Analysis
* **Demographics:** The **56+ age group** contributes the highest spend (**₹329M**), with a balanced gender split (**53.1% Male** vs. **46.9% Female**) and an average of **25 orders per customer**.
* **Top Cities:** **Vijayawada (₹26.7M)**, **Chennai (₹24.1M)**, and **Aurangabad (₹23.2M)** lead city-level sales.

---

## Dashboard Previews
*(Add your exported dashboard screenshots in the `images/` folder to display them here)*

* **Data Model:** `images/data_model.png`
* **Sales Overview:** `images/sales_overview.png`
* **Product Analysis:** `images/product_analysis.png`
* **Customer Analysis:** `images/customer_analysis.png`
