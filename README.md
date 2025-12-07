# iPhone Transaction Analysis & Performance Dashboard

This project analyzes iPhone transaction data to provide insights into customer behavior, sales performance, and product trends. The analysis includes comprehensive data cleaning, transformation, and the creation of an interactive Power BI dashboard for data visualization and business intelligence.

## Business Context

In today's competitive smartphone market, understanding customer purchasing patterns and transaction behaviors is crucial for making data-driven decisions. This analysis aims to provide valuable insights that can help optimize inventory management, identify high-value customer segments, and improve sales strategies for iPhone products.

## Project Structure

```
Iphone-Transaction-analys/
│
├── Raw Data/                    # Original data files
│   ├── customers.csv           # Customer information
│   ├── products.csv            # Product catalog
│   ├── transaction_details.csv # Detailed transaction information
│   └── transactions.csv        # Transaction summaries
│
├── Processed_Data/             # Output from data processing
│   ├── merged_iphone_data.csv  # Final merged dataset
│   └── dataset_summary.csv     # Summary of datasets
│
├── Dashboard/                  # Power BI dashboard file
│   └── Perfomance Dashboard.pbix
│
├── Preview/                    # Dashboard screenshots
│   ├── Customer Behavior.png
│   └── Sales Performance.png
│
├── complete_iphone_analysis.ipynb  # Main analysis notebook
└── README.md                     # Project documentation
```

## Dashboard Overview

The interactive Power BI dashboard provides key insights into:
- **Customer Behavior Analysis**: Demographics, purchasing patterns, and customer segments
- **Sales Performance**: Revenue trends, product performance, and seasonal patterns
- **Product Analysis**: Popular models, storage preferences, and pricing strategies
- **Geographic Insights**: Regional sales distribution and location-based trends
- **Payment Analysis**: Preferred payment methods and transaction patterns

## Data Sources

1. **customers.csv**: Contains customer information including ID, name, contact details, location, and preferred products
2. **products.csv**: Product catalog with details like name, category, brand, price, storage, color, etc.
3. **transactions.csv**: Summary of transactions with customer, date, payment method, totals, etc.
4. **transaction_details.csv**: Detailed breakdown of each product in a transaction with quantities and prices

## Dashboard Previews

<div align="center">
  <img src="Preview/Customer Behavior.png" alt="Customer Behavior Dashboard" width="800" height="450">
  <p><b>Customer Behavior Dashboard</b></p>
  <br>
  <img src="Preview/Sales Performance.png" alt="Sales Performance Dashboard" width="800" height="450">
  <p><b>Sales Performance Dashboard</b></p>
</div>

## Process Performed

1. **Data Understanding**: Exploration of each dataset's structure, content, and quality
2. **Data Cleaning**: 
   - Removal of duplicates
   - Handling of missing values
   - Data type conversions
   - Standardization of formats
3. **Data Merging**: Joining all datasets into a single comprehensive table based on common keys
4. **Validation**: Checking the integrity of the merged dataset
5. **Analysis & Visualization**: Basic insights and visualizations

## Key Relationships

- `customers.csv` and `transactions.csv` are linked by `customer_id`
- `transactions.csv` and `transaction_details.csv` are linked by `transaction_id`
- `transaction_details.csv` and `products.csv` are linked by `product_id`

## Output Files

- **merged_iphone_data.csv**: The final merged dataset containing all information in one table
- **dataset_summary.csv**: Summary of original and final dataset dimensions
- **complete_iphone_analysis.ipynb**: Jupyter notebook with complete analysis process

## Technical Skills Demonstrated

This project showcases expertise in:
- **Data Processing & Analysis**: Python (pandas, numpy), data cleaning and transformation
- **Data Visualization**: Power BI dashboard creation with interactive visualizations
- **Data Integration**: Merging multiple data sources with complex relationships
- **Statistical Analysis**: Identifying patterns, trends, and correlations in transaction data
- **Business Intelligence**: Translating raw data into actionable business insights
- **Dashboard Design**: Creating user-friendly, visually appealing performance dashboards

## How to Run

1. Make sure you have Python 3.x installed with pandas, numpy, matplotlib, and seaborn libraries
2. Ensure the `Raw Data` folder with all CSV files is in the project directory
3. Run the Jupyter notebook `complete_iphone_analysis.ipynb` in sequence
4. The processed data will be saved in the `Processed_Data` folder
5. Open the Power BI file `Dashboard/Perfomance Dashboard.pbix` to view the interactive dashboard

## Key Insights & Conclusions

This analysis and dashboard provide several important business insights:

- **Customer Segmentation**: Identification of high-value customer segments based on purchasing behavior
- **Product Preferences**: Understanding of popular iPhone models, storage capacities, and color preferences
- **Seasonal Trends**: Recognition of sales patterns and peak purchasing periods
- **Geographic Performance**: Regional sales performance and customer distribution
- **Payment Patterns**: Preferred payment methods and their correlation with purchase values

These insights can help inform inventory management, marketing strategies, and sales optimization decisions. The interactive dashboard enables stakeholders to explore data dynamically and make data-driven decisions to improve business performance.

## About the Author

This project was developed as part of a data analysis portfolio to demonstrate expertise in data processing, analysis, and visualization. For questions or opportunities, feel free to connect.

---

*Created with ❤️ for data-driven decision making*