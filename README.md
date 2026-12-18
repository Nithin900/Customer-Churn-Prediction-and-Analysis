**Customer Churn Analysis** 

**Problem Statement**

Customer churn has been identified as a significant issue for businesses, where 16.8% of the total customers have churned. 
The early churn, particularly for customers with a tenure of 0-9 months and those who have made only one purchase, indicates that immediate action is required to understand the factors driving this behavior. 
The key challenge is to retain customers who might be one-time or seasonal buyers and address the high churn rates observed in certain demographic groups and city tiers.

**Solution Statement**

This project seeks to analyze customer churn patterns, identify the contributing factors, and provide actionable insights to reduce churn. 
Through a detailed analysis of customer data, including their purchase behavior, complaints, and satisfaction levels, several trends have been identified that can inform targeted retention strategies. 
The goal is to implement marketing and customer service tactics that enhance customer loyalty and reduce churn rates, especially in at-risk groups.

**Insights**

* Churn Rate: 16.8% of customers have churned, with a particular focus needed on retaining customers who churn early in their lifecycle (0-9 months).
* Last Purchase Behavior: 17.5% of customers churned shortly after their last purchase, indicating a pattern of one-time or seasonal buyers.
* City Tier Analysis: City tiers 1 and 3 show high churn rates despite a large number of orders from both genders, highlighting a need to focus on these regions.
* Complaint Handling: A significant number of churned customers (508) had made complaints, but 440 customers churned without any complaints, pointing to areas of improvement in customer service.
* Debit Card Users: Customers who use debit cards tend to spend the most time on the app and have the highest satisfaction rates, which can be leveraged to design targeted loyalty programs.

Recommendations
* Customer Surveys & Feedback: Regular surveys and feedback emails to understand customer satisfaction and address concerns early on.
* Special Offers & Deals: Offering tailored deals, discounted plans, and loyalty programs to high-risk customers to retain them.
* Complaint Resolution: Focus on resolving customer complaints promptly and effectively to prevent further churn.
* Targeted Marketing: Design specific marketing strategies for city tiers 1 and 3 to lower churn rates and enhance customer engagement.

**Technologies Used**
* Data Analysis: Python, SQL
* Visualization: Tableau, Excel
* Machine learning: NumPy, Pandas, Matplotlib, Scikit-Learn
* Reporting: Insights drawn from customer data and visualizations

**How to Run the Project**
* Dataset: Ensure that the customer churn dataset is properly loaded in a suitable environment like Jupyter Notebook or Python IDE.
* Scripts: Run the analysis script provided in the analysis.py file to generate the insights and visualizations.
* Visualization: Use Tableau or Excel for further data exploration and to present visual insights.
* Reporting: Follow the insights and recommendations sections to implement marketing strategies and customer service improvements.

**Future Work:**

* Incorporate additional data points, such as years of experience and location.
* Explore different visualization techniques to enhance data presentation.
* Develop interactive visualizations for deeper insights.

**Contributing:**

Contributions are welcome! Please submit pull requests with any improvements or enhancements.

**License**
This project is licensed under the MIT License.

**Repository Layout**
* `notebooks/` – `Customer-Churn.ipynb`, the analysis and model notebook
* `data/` – `Telco-Customer-Churn.csv` and `churn_cleaned` (the cleaned dataset saved as a pandas pickle)
* `reports/` – `Churn_Analytics.html` (exported notebook), `Insights.pdf` and the `Customer Churn.pptx` deck

Each folder also has a `category/<folder>` branch for work on that part before merging into `main`.
