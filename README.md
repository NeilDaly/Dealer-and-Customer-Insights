# Dealer and Customer Insights

## Introduction
In my current role as a Software Analyst, I regularly use SQL, Excel, and API analysis to investigate system behavior, validate data integrity, and support product testing. In addition to these responsibilities, I am often tasked with performing deeper analysis on specific dealerships and their customers.

For this project, the objective was to analyze a selected group of dealerships to better understand their revenue performance and how their customers spend their money. This included identifying spending patterns, revenue distribution, and key trends across the dealerships.

The report is structured across separate pages to allow for both dealer-level and customer-level analysis. One page focuses on comparing dealer performance, while another highlights customer spending behavior. This structure allows users to quickly identify trends, evaluate dealership performance over time, and better understand how customer activity contributes to overall revenue.

### Report Link
[Dealer and Customer Insights Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMzMxYjI5ZjQtNGUzMi00MjY5LWJiZGEtODQxM2I5Y2JlZWYyIiwidCI6ImRmNWVjYzFhLWFkZGItNGQ0Mi04MDg1LTUyODNiZTk1YzYxMCJ9)

## Project Objectives
The purpose of this dashboard was to help leadership understand dealer revenue performance, customer behavior, and key growth drivers at both the dealership and customer levels.
The primary questions this analysis aimed to answer were:

1. Which dealerships are generating the most revenue?
2. Is revenue growing or declining month-over-month?
3. What is the revenue mix between customer, warranty, and internal repair orders?
4. Are dealerships relying heavily on repeat customers?
5. Which customer segments generate the most value?
6. Which dealerships demonstrate the strongest revenue growth trends over time?

## Data Sources
As this report was developed alongside my day-to-day responsibilities, the required data was already available within the system. The primary task was identifying the relevant tables and writing SQL queries to extract the necessary information.

The following data sources were used:

**Repair Order Table:**
- Contains repair order transactions and associated revenue values.
- Includes gross repair order value and the pay type classification (Customer, Warranty, Internal).

**Vehicle Table:**
- Contains vehicle information along with associated sales details.
- Includes a Sold Date field, which was used to determine whether a vehicle had been sold.

**Contacts Table:**
- Contains customer contact information.
- This table was joined with the Repair Order table to calculate:
    - Total number of customer visits
    - Total customer spend across repair orders

## Skills Showcased
This Project demonstrates several core data analytics and Power BI capabilities used to transform raw data into meaningful business insights:

- **Dashboard Design:** Designed an intuitive and visually clear dashboard layout to effectively communicate key insights and support data-driven decision making.
- **SQL Data Extraction:** Constructed SQL queries to retrieve relevant data from source systems, ensuring only necessary data was loaded into the reporting environment.
- **Data Transformation (ETL) with Power Query:** Scrubbed, molded and prepared the raw data for analysis. This includes adjusting data types, expanding nested Records into Tables and creating new columns where necessary.
- **Data Modeling (Star Schema):** Designed a Relational Data Model using a Star Schema structure, connecting fact tables to dimension tables to enable efficient filtering, accurate aggregations and scalable analysis.
- **DAX Calculations (Explicit Measures):** Created Analytical Measures using DAX, to calculate metrics such as Total Revenue, Repair Order Counts, Average Spend per Visit and Month-over-Month Revenue Growth Percentage.
- **Time Intelligence:** Implemented a Custom Date Table to support time-based analysis, enabling calculations such as Monthly Revenue Trends and Month-over-Month growth.
- **Visualizations Utilized:**
    - **Core Charts:** Column, Line, Histogram and Clustered Bar Charts were used to compare Dealership and Manufacturer Performance and to track Revenue trends over time.
    - **KPI Cards:** Cards were employed to display key metrics, such as the Total Revenue and Average Repair Order Values for quick performance monitoring.
- **Interactive Reporting Features:**
    - **Slicers:** Used to dynamically filter the Reports by time period and other types such as Dealership, Manufacturer and Customer Type to explore insights from multiple perspectives.
- **Data Cleaning & Quality Management:** Handled missing values, corrected date inconsistencies, and removed outliers to ensure reliable analysis and accurate reporting.
- **Business Analysis & Insight Generation:** Analyzed dealership performance and customer behavior to identify trends, customer spending patterns and revenue drivers that could support business decision making.
- **Analytical Storytelling:** Translated analytical findings into clear business insights, highlighting trends and potential operational opportunities within dealership performance and customer behavior.
---

## Report Overview (Dealer Performance)
This report consolidates dealership performance data into a single focused page designed to provide leadership with a clear, high-level overview without overwhelming the user. The layout was intentionally designed to guide the viewer through the most important information in a logical and intuitive way, allowing key insights to be quickly identified.

The dashboard highlights the most critical dealership performance metrics at a glance, enabling leadership to monitor performance and compare results across multiple dealerships and manufacturers. By presenting these insights in a streamlined format, the report helps support more informed business decisions.

From a strategic perspective, understanding which dealerships and manufacturers generate the highest service revenue can help identify key business relationships. For example, dealerships with strong revenue performance may represent valuable long-term partnerships for the dealership management system (DMS) software. Maintaining strong relationships with high-performing dealerships can also support broader business growth, as successful implementations often influence adoption across other dealerships within the same manufacturer network.

Additionally, the report allows for comparative analysis across dealerships, manufacturers, and regions. This makes it easier to identify high-performing locations and highlight potential areas where lower-performing dealerships may be able to improve by adopting similar operational practices.

![Dealer Performance](/Images/Dealer%20Performance.png)

This page acts as the primary landing view for dealership performance analysis. It provides a concise summary of all dealerships or any selected subset filtered through slicers, allowing users to easily compare performance across different dimensions.

The report displays several key performance indicators (KPIs), including:
- Total Revenue
- Vehicles Sold
- Total Repair Order Count
- Average Repair Order Value
- Total Customer Count

In addition to these summary metrics, the report includes a monthly revenue trend line chart, which visualizes month-over-month revenue changes based on the selected date range. This allows users to track revenue trends over time and compare growth patterns across dealerships and manufacturers.

By combining high-level KPIs with time-based trend analysis, the report provides leadership with a clear and accessible view of dealership performance, helping them identify trends, evaluate partnerships, and make more informed strategic decisions.

## Report Overview (Customer Insights)
This report consolidates all customer-level information, providing a more granular view of revenue and the factors contributing to it. The dashboard is designed to give leadership a clear overview of customer spend segmentation, loyalty, pay type contributions, and individual customer spending, including average spend per visit. By focusing on customer-level insights, leadership can see not only where revenue is coming from but also identify high-value customers and lower-spending customers who could benefit from targeted marketing campaigns or special offers.

![Customer Insights](/Images/Customer%20Insights.png)

Customer segmentation is a key feature of this report, grouping customers into clearly defined tiers based on their spend. This allows stakeholders to:
- Identify high-value customers driving a disproportionate share of revenue.
- Recognize medium-value customers with potential to increase engagement.
- Target lower-value or low-spending customers with strategies to encourage repeat visits.

When combined with the Dealer Performance Summary Table, this report enables a comprehensive view of each customer’s total spend, average spend per visit, pay type distribution, and segmentation tier. These insights are especially valuable for marketing and customer strategy teams, as they provide actionable information to optimize customer engagement, improve retention, and increase overall revenue contribution by customer segment.

---

## Key Insights
1. **Dealership Performance Varies Significantly Across Locations:**
The analysis revealed noticeable differences in total service revenue across dealerships. While some locations consistently generate strong revenue performance, others operate at significantly lower levels. These differences may reflect variations in service demand, operational efficiency, local market conditions, or customer retention practices.
- **Business Implication:**
High-performing dealerships may have operational practices, customer engagement strategies, or service offerings that could be studied and potentially replicated across other locations to improve overall network performance.

2. **Customer-Paid Repair Orders Drive the Majority of Revenue:**
Customer-paid repair orders account for the largest share of total service revenue compared to warranty or internal repairs. This indicates that the majority of service revenue is generated directly from customer maintenance and repair activity.
- **Business Implication:**
Customer-paid repairs typically generate higher margins than warranty or internal work. As a result, strategies focused on improving customer retention, service engagement, and preventative maintenance scheduling could significantly increase overall service profitability.

3. **Customer Spending is Highly Concentrated:**
Customer segmentation revealed that a relatively small group of high-spending customers contributes a disproportionately large share of total service revenue. Meanwhile, the majority of customers fall within medium or lower spending segments.
- **Business Implication:**
High-value customers represent a critical revenue segment. Retention strategies such as loyalty programs, targeted promotions, or personalized service reminders could help maintain engagement with these customers and protect a significant portion of dealership revenue.

4. **Visit Frequency Strongly Influences Total Customer Spend:**
The analysis shows a strong relationship between visit frequency and total customer spend. Customers who visit more frequently tend to generate significantly higher total service revenue over time.
- **Business Implication:**
Encouraging repeat service visits through maintenance reminders, service packages, or scheduled maintenance plans could increase customer lifetime value and drive more consistent revenue.

5. **Revenue Trends Show Seasonal Patterns:**
Monthly revenue analysis suggests fluctuations in service revenue throughout the year, indicating potential seasonal patterns in customer maintenance and repair behavior.
- **Business Implication:**
Understanding these seasonal trends can help dealerships better plan staffing levels, service capacity, and marketing initiatives during peak and slower service periods.

## Business Recommendations
After the data was collected, the reports were developed, and the analysis was completed, several recommendations were identified based on the findings:

- **Implement targeted loyalty campaigns for high-value customers:**
High-value customers contribute a disproportionate share of total service revenue. Targeted loyalty initiatives such as service discounts, priority scheduling, or personalized maintenance reminders could help strengthen retention and protect this critical revenue segment.

- **Identify medium-value customers with potential to become high-value customers:**
Medium-spending customers represent an opportunity for growth. By identifying customers with increasing visit frequency or rising service spend, dealerships could encourage additional service engagement through targeted promotions or service bundles.

- **Monitor low-spend customers for potential churn risk:**
Customers with low visit frequency or low spending may be at risk of disengaging from dealership services. Monitoring this segment and implementing re-engagement strategies, such as maintenance reminders or promotional offers, may help increase retention.

- **Investigate best practices from high-performing dealerships:**
Since some dealerships consistently outperform others in service revenue, further analysis could identify operational practices, service offerings, or customer engagement strategies that may be replicated across lower-performing locations.

These recommendations highlight opportunities for the marketing and service teams to better prioritize customer engagement strategies. By focusing on customer retention and service engagement, dealerships could potentially increase overall customer lifetime value and improve the return on investment of marketing campaigns.

---

### Conclusion
Overall, completing this project was both challenging and rewarding. It pushed me to expand my knowledge and apply a wide range of analytical and technical skills throughout the process. From data extraction and transformation to modeling and visualization, this project required me to think critically about both the technical implementation and the business value of the analysis.

During the initial planning phase, I developed a wireframe to outline the overall structure and layout of the dashboard. Establishing a clear foundation early helped guide the rest of the development process. Once the data was extracted and I began exploring what information was available, I revisited parts of the design—particularly the customer analysis section—to ensure that the visuals being presented provided meaningful and actionable insights.

This iterative process helped refine the dashboard to better highlight the most relevant metrics and trends. By examining the available data and considering what would be most valuable to stakeholders, I focused on presenting insights that directly addressed the key business questions outlined at the beginning of the project.

Through this experience, I strengthened my ability to think beyond simply presenting data and instead focus on the broader analytical story. The project helped me improve how I evaluate which metrics are meaningful, how specific insights should be presented, and how to balance detailed information without overwhelming the report with unnecessary complexity.

Overall, this project helped me further develop my analytical thinking, data storytelling, and dashboard design skills while reinforcing the importance of connecting data insights to real business questions.

### Closing Remarks
This project demonstrates my ability to combine technical tools and analytical thinking to transform raw data into meaningful insights. By leveraging SQL for data extraction, Excel for data preparation and validation, and Power BI for data modeling and visualization, I was able to create a clear and actionable view of both dealer and customer performance.

The final result is a set of streamlined reports that allow stakeholders to quickly understand key trends, compare performance across dealerships, regions, and manufacturers, and make more informed decisions based on the available data.

In addition to supporting management with data-driven decision making, the reports successfully address the key questions outlined at the beginning of the project. By translating complex data into clear insights and visualizations, the analysis provides a practical framework for evaluating dealer performance, understanding customer behavior, and identifying potential opportunities for improvement.