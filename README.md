# E-Commerce Sales Analysis Using Python

## Project Overview
This project analyzes a sample e-commerce sales dataset to understand sales performance across products, categories and cities. The objective is to identify revenue drivers, evaluate product demand and generate actionable business insights using Python.

## Tools and Technologies
- Python
- Pandas — data manipulation and analysis
- NumPy — imported numerical computing library
- Matplotlib — data visualization
- Jupyter Notebook — development environment

## Dataset
The project uses a manually created sample dataset containing 20 orders, 6 products, 2 categories and 3 cities. It is not real company transaction data.

| Column | Description |
|---|---|
| Order_ID | Unique order identifier |
| Product | Product name |
| Category | Product category |
| Quantity | Units sold |
| Price | Unit price in INR |
| City | City of sale |
| Revenue | Calculated as Quantity × Price |

The original six columns are provided in `sales_data.csv`. The notebook creates the same data directly and calculates Revenue during analysis.

## Project Workflow
1. Import Python libraries and create the dataset.
2. Explore data structure and descriptive statistics.
3. Check missing values and remove duplicates.
4. Calculate revenue and key performance indicators (KPIs).
5. Analyze sales by product, category and city.
6. Visualize results and summarize business insights.

## Key Performance Indicators
| KPI | Result |
|---|---:|
| Total Revenue | ₹9,78,500 |
| Total Orders | 20 |
| Total Quantity Sold | 111 |
| Average Order Value | ₹48,925 |

## Data Visualization
### Revenue by Product
![Revenue by Product](images/revenue_by_product.png)

### Revenue Distribution by Category
![Revenue by Category](images/revenue_by_category.png)

### Revenue by City
![Revenue by City](images/revenue_by_city.png)

## Key Findings
- Laptop generated the highest revenue of ₹4,00,000.
- Mouse was the best-selling product by quantity, with 37 units sold.
- Electronics contributed ₹9,05,000, approximately 92.5% of total revenue.
- Mumbai recorded the highest revenue of ₹4,05,000, followed by Pune at ₹3,97,000.

## Business Recommendations
- Monitor inventory availability for high-revenue products such as laptops.
- Explore accessory bundles to increase order value.
- Investigate regional demand before expanding city-specific marketing.

These are exploratory recommendations based on a small sample, not validated commercial conclusions.

## How to Run
1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```
5. Open `ecommerce_sales_analysis.ipynb` and run all cells.

## Project Structure
```text
Ecommerce-Sales-Analysis-Python/
├── README.md
├── ecommerce_sales_analysis.ipynb
├── sales_data.csv
├── requirements.txt
├── .gitignore
└── images/
    ├── revenue_by_product.png
    ├── revenue_by_category.png
    └── revenue_by_city.png
```

## Conclusion
This project demonstrates foundational data analysis skills, including data exploration, cleaning, aggregation, KPI reporting, visualization and interpretation of business results. Future improvements could include a larger transaction dataset, date-based trend analysis and profitability metrics.
