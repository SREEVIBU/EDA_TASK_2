🛒 Amazon Products Exploratory Data Analysis (EDA)
📋 Project Overview

This project performs Exploratory Data Analysis (EDA) on an Amazon product dataset.
The aim is to understand product pricing, discount trends, customer ratings, and category-wise performance using Python.

The analysis is done using EDA_TASK_2.ipynb, which walks through data cleaning, transformation, visualization, and insights generation.

🧰 Libraries & Tools Used

Python 3.x

pandas → Data cleaning and analysis

numpy → Numerical operations

matplotlib → Data visualization

seaborn → Statistical visualization

plotly (optional) → Interactive graphs

🧾 Dataset Description

The amazon.csv file contains product data scraped from Amazon.
It includes details such as pricing, discount percentage, ratings, and category.

Column Name	Description
product_name	Name or title of the product
discounted_price	Price after discount
actual_price	Original price before discount
discount_percentage	Percentage of discount offered
rating	Average customer rating
rating_count	Number of customer reviews
category	Product category (e.g., electronics, clothing, etc.)
link	URL to the product page

(Your actual columns may vary — update this table as per your dataset.)

📊 Key Analysis Performed

Data type correction and missing value handling

Cleaning price and discount columns

Statistical summary and distribution analysis

Correlation analysis between price, discount, and ratings

Category-wise aggregation and visualization

Heatmaps, boxplots, and bar charts to uncover trends

📈 Example Insights

Categories with highest average ratings

Relationship between discount percentage and rating count

Most expensive vs most discounted product segments

Distribution of products by category

🏁 Conclusion

The exploratory data analysis on the Amazon product dataset provided valuable insights into pricing strategies, discount patterns, and customer behavior across various product categories.

Key findings include:

Price and discount analysis revealed that higher discounts often attract more customer engagement (higher rating counts), though not always higher satisfaction (ratings).

Category-level insights showed certain categories consistently maintain strong customer ratings, suggesting better product quality or brand trust.

Correlation studies indicated a moderate relationship between discounts and product popularity, emphasizing the role of price in customer decisions.

Outlier detection helped identify unusually priced items and potential data quality issues.

Overall, the EDA demonstrates how structured data cleaning and visualization can uncover meaningful patterns from raw e-commerce data.
These findings can guide marketing strategies, product positioning, and pricing optimizations for online retail platforms like Amazon.