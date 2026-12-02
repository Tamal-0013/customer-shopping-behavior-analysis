# Customer Shopping Behavior Analysis

End-to-end data analytics project analyzing customer shopping behavior across **3,900 transactions** using **Python**, **MySQL**, **Power BI**, and an executive summary report.

---

## Project Structure

| File | Description |
| :--- | :--- |
| `customer_shopping_behavior.csv` | Raw retail transaction dataset (3,900 rows, 18 columns) |
| `customer_behavior.ipynb` | Data cleaning, feature engineering, and MySQL ETL pipeline |
| `customer_shopping_behavior.sql` | 10 SQL queries answering key business questions |
| `customer_behavior.pbix` | 3-page interactive Power BI dashboard |
| `Customer Behavior report.docx` | Written summary report with KPIs and insights |
| `requirements.txt` | Python dependencies required to run the notebook |

---

## Data Pipeline & Workflow

### 1. Data Cleaning & Feature Engineering (`customer_behavior.ipynb`)
- Inspected schema, summary statistics, and missing values (`37` missing values in `Review Rating`).
- Imputed missing `Review Rating` values using the **median rating per `Category`**.
- Standardized all column names to lowercase `snake_case` and renamed `purchase_amount_(usd)` to `purchase_amount`.
- Engineered `age_group` quartiles (`Young Adult`, `Adult`, `Middle-aged`, `Senior`).
- Mapped `frequency_of_purchases` categories to numeric `purchases_frequency_days` (`7`, `14`, `30`, `91`, `365`).
- Verified `discount_applied` and `promo_code_used` were identical across all rows and dropped `promo_code_used`.
- Exported the cleaned 3,900-row table (`customer_shopping_behavior`) to a MySQL database (`customer_behavior`) using SQLAlchemy.

### 2. SQL Business Analysis (`customer_shopping_behavior.sql`)
Answers 10 analytical questions:
1. Total revenue by gender
2. Discount users who spent at or above the average purchase amount
3. Top 5 products by average review rating
4. Average purchase amount: Standard vs. Express shipping
5. Subscribers vs. non-subscribers: customer count, average spend, and total revenue
6. Top 5 products with the highest discount usage rate
7. Customer segmentation (`New`, `Returning`, `Loyal`) by previous purchases
8. Top 3 most purchased products within each category (`ROW_NUMBER()`)
9. Subscription distribution among repeat buyers (`previous_purchases > 5`)
10. Total revenue contribution by `age_group`

### 3. Power BI Dashboard (`customer_behavior.pbix`)
A 3-page interactive Power BI report featuring KPI cards, donut/bar/column/area charts, slicers (`Subscription Status`, `Gender`, `Category`), a gauge, a decomposition tree, and a pivot table.

---

## Key Findings (`Customer Behavior report.docx`)

- **Total Revenue:** $233,080 across **3,900** customers
- **Average Purchase Amount:** $59.76
- **Average Review Rating:** 3.75 / 5.0
- **Gender Breakdown:** 68% Male (2,652) | 32% Female (1,248)
- **Subscription Rate:** 27% Subscribers (1,053) | 73% Non-subscribers (2,847)
- **Top Category:** Clothing ($104K)
- **Top Payment Methods:** PayPal, Credit Card, Cash, Debit Card, Venmo
- **Top Locations by Sales:** Montana, California, Idaho, Illinois, Alabama

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/Tamal-0013/project_2.git
   cd customer-shopping-behavior-analysis
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure MySQL**
   - Create a MySQL database named `customer_behavior`.
   - Update the SQLAlchemy connection string in `customer_behavior.ipynb` with your MySQL username and password before running the notebook.

4. **Explore SQL & Dashboard**
   - Run the queries in `customer_shopping_behavior.sql` against your `customer_behavior` database.
   - Open `customer_behavior.pbix` in Power BI Desktop to interact with the dashboard.
