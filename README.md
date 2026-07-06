Retail Sales Performance Analysis

Project Overview
An end-to-end data analysis project analysing 9,994 sales transactions 
from a US Superstore to uncover profit drivers, regional performance, 
seasonal trends, and the impact of discounting on profitability.

Tools Used: Python, Pandas, Matplotlib, Seaborn, Power BI

 Business Questions Answered
1. Which region generates the most sales and profit?
2. Which product category and sub-category is most profitable?
3. What is the monthly sales trend over the years?
4. How does discount percentage affect profit?
5. Which customer segment is most valuable?


 Key Findings

1. Regional Performance
- **West region** leads in both sales ($725K) and profit ($108K)
- **Central region** is concerning — 3rd highest sales but lowest 
profit margin, suggesting heavy discounting or high costs

2. Category & Product Insights
- **Technology** is the most profitable category (15.6% margin)
- **Furniture** is dangerous — high sales ($742K) but only 3.88% margin
- **Tables and Bookcases** are loss-making sub-categories
- **Paper** has the highest profit margin at 42%

3. Seasonal Trends
- Consistent year-over-year growth from 2014 to 2017
- Clear sales spikes every **September and November**
- Recommends increased inventory before these months

4. Discount Impact 
- Orders with **0-20% discount** are profitable
- Any discount **above 20% results in losses**
- 1,166 orders were given 21-80% discount — directly causing losses
- **Recommendation: Cap discounts at 20%**

5. Customer Segments
- **Consumer** segment has highest total profit ($134K)
- **Home Office** has best profit margin (14.29%) and highest 
average order value ($240.97)
- Recommendation: Focus acquisition efforts on Home Office segment


 Dashboard
Built an interactive Power BI dashboard with:
- KPI cards for Total Sales, Profit, and Orders
- Regional, Category, and Segment performance charts
- Monthly sales trend analysis
- Discount impact visualisation
- Interactive slicers for Year, Region, and Category


 Project Structure
 superstore-analysis/
├── 📁 data/          — Raw and cleaned datasets
├── 📁 charts/        — All exported visualisations
├── 📁 notebooks/     — Jupyter notebook with full analysis
└── 📄 README.md      — Project documentation
Dataset
Source: [Sample Superstore Dataset — Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- 9,994 rows | 21 original columns | 24 after feature engineering
- Covers 2014—2017 US retail transactions


How to Run
1. Clone this repository
2. Install dependencies: `python -m pip install pandas numpy 
matplotlib seaborn openpyxl jupyter`
3. Open `notebooks/01_data_cleaning.ipynb` in VS Code or Jupyter
4. Run all cells in order
5. Open Power BI dashboard file for interactive visualisationDataset
Source: [Sample Superstore Dataset — Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- 9,994 rows | 21 original columns | 24 after feature engineering
- Covers 2014—2017 US retail transactions

