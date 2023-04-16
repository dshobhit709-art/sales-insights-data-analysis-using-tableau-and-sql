<h1 align="center">Sales Insights - Data Analysis using Tableau and SQL</h1>

**This repository contains India-based Hardware company Sales Insights - A Data Analysis Project performed using Tableau and SQL as part of a comprehensive data science workflow.**

For more details, refer to the project documentation and data roadmaps included in this repository.

### About Project

- Performed India-based hardware company sales insights - A Data Analysis project.

- Developed ETL mappings using SQL to extract the data from unstructured sources and transformed it to the staging area to conduct data cleaning and design a star schema data model on Tableau.

- Developed a Tableau dashboard to perform analysis, producing quantitative visualizations in Tableau to draw valuable insights based on different parameters affecting the company performance year on year and further provide business solutions.

## Technologies used

* Advance Excel
* MySQL | SQL Server
* Tableau | Power BI
* Statistics

## Certifications and Standards

- Data Visualization with Tableau - Simplilearn
  
- Databases and SQL for Data Science with Python - IBM

- Statistics for Data Science with Python - IBM

- Data Visualization with Advanced Excel - PWC

## Project - India based Hardware company Sales Insights - Data Analysis performed on Tableau and SQL
  
### Tableau Dashboard Link

### Problem Statements
The Sales Director aims to analyze the performance of the company across various Indian states to optimize pricing and discount strategies.

- Q1. Revenue breakdown by cities.

- Q2. Revenue breakdown by years and months.

- Q3. Top 5 customers by revenue and sales quantity.

- Q4. Top 5 Products by revenue.
  
- Q5. Net Profit and Profit Margin by Market

### Approach - Project Planning and Aims Grid
  
#### 1. Purpose: What? Why? What do we want to achieve?
To unlock sales insights that were previously unavailable to the sales team for decision support and automate them to reduce manual time spent in data gathering.

#### 2. Stakeholders: Who will be involved?
- Sales Director
- IT Team
- Customer Service Team
- Data and Analytics Team

#### 3. End Result: What do we want to achieve?
An automated dashboard providing quick and latest sales insights in order to support data-driven decision making.

#### 4. Success Criteria: What will be our success criteria?
- Dashboards uncovering sales order insights with latest data available.
- Sales team able to take better decisions and prove 10% cost savings of total spend.
- Sales analysts stop data gathering manually in order to save 20% of their business time and reinvest it in value-added activity.

### Data Analysis - Approach
The project follows a structured data flow from the source database through an ETL process, culminating in a visual dashboard for stakeholder review.

### Setup Process
  
Step 1: Download the database files: "db_dump.sql" or "db_dump.xlsx"

Step 2: Import the data into MySQL and perform ETL (Extract, Transform, Load) as required.

Step 3: Use Tableau Public or Tableau Desktop to perform the Data Analysis.
  
Step 4: Connect Tableau with the MySQL database or Excel database.
  
Step 5: Save the analysis file as .twb or .twbx.

## Data Analysis Using SQL
  
1. Show all customer records
    `SELECT * FROM customers;`

2. Show total number of customers
    `SELECT count(*) FROM customers;`

3. Show transactions for Chennai market (market code for Chennai is Mark001)
    `SELECT * FROM transactions where market_code='Mark001';`

4. Show distinct product codes that were sold in Chennai.
    `SELECT distinct product_code FROM transactions where market_code='Mark001';`

5. Show transactions where currency is US dollars.
    `SELECT * from transactions where currency="USD"`

6. Show transactions in 2020 join by date table.
    `SELECT transactions.*, date.* FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020;`

7. Show total revenue in year 2020.
    `SELECT SUM(transactions.sales_amount) FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020 and transactions.currency="INR\r" or transactions.currency="USD\r";`
	
8. Show total revenue in year 2020, January Month.
    `SELECT SUM(transactions.sales_amount) FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020 and date.month_name="January" and (transactions.currency="INR\r" or transactions.currency="USD\r");`

9. Show total revenue in year 2020 in Chennai.
    `SELECT SUM(transactions.sales_amount) FROM transactions INNER JOIN date ON transactions.order_date=date.date where date.year=2020 and transactions.market_code="Mark001";`

## Data Analysis Using Tableau 
  
### Tableau Public Dashboards: Revenue and Profit Analysis

#### Creating Star Schema in Tableau
The data model is structured using a Star Schema, connecting fact tables with dimension tables for optimized query performance and clear visualization.

#### Tableau Dashboard - Revenue Analysis
The revenue dashboard provides a high-level overview of total sales, market trends, and top-performing regions.

#### Tableau Dashboard - Profit Analysis
The profit analysis dashboard focuses on margin trends and identifies areas for cost optimization.
  
## Project References

| Sr.No. | References | Links |
|------|--------------------|---------------------|
| 1 | Tableau Project Dashboard | Revenue and Profit Analysis |
| 2 | MySQL Installation | Technical Documentation |
| 3 | OLTP and OLAP | Database Management Concepts |
| 4 | Star Schema: Fact Table and Dimension Table | Data Modeling Standards |

## Maintainer

**Shobhit Dixit**
AI/ML Engineer

Shobhit is an AI/ML Engineer with 4 years of experience building and deploying production-grade machine learning and generative AI systems. He specializes in optimizing end-to-end ML pipelines and delivering measurable business impact through advanced data analytics and real-time inference architectures.

### Contact Information

- **Email:** dshobhit709@gmail.com
- **LinkedIn:** linkedin.com/in/shobhit-dixit
- **GitHub:** github.com/shobhit-dixit

For any queries or collaboration opportunities regarding this project, feel free to reach out via the links above.