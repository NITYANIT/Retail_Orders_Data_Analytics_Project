# Retail Orders Data Analytics Project
### Python | Pandas | SQL Server | SQL

## 1. Project Overview

This project focuses on analyzing retail order data to understand sales performance, product profitability, customer segments, and regional trends.

The project follows a data analytics workflow, starting with raw CSV data, processing it using Python and Pandas, and storing it in Microsoft SQL Server for further analysis.

**Dataset size:** 9,994 records  
**Number of columns:** 16

## 2. Problem Statement

Retail businesses generate large volumes of transactional data. However, raw data does not directly provide meaningful insights into business performance.

The objective of this project is to analyze retail order data and answer important business questions, such as:

- Which product categories generate the highest sales?
- Which products and sub-categories are more profitable?
- Which regions contribute the most to overall sales?
- How do discounts affect profitability?
- Which customer segments generate the highest revenue?
- What are the monthly and yearly sales trends?

The goal is to transform raw transactional data into meaningful information that can support better business decisions.

## 3. Dataset Description

The dataset contains retail order information with the following 16 columns:

| Column | Description |
|---|---|
| order_id | Unique order identifier |
| order_date | Date on which the order was placed |
| ship_mode | Shipping method |
| segment | Customer segment |
| country | Country of the order |
| city | City of the order |
| state | State of the order |
| postal_code | Postal code |
| region | Geographical region |
| category | Product category |
| sub_category | Product sub-category |
| product_id | Product identifier |
| quantity | Number of units ordered |
| discount | Discount applied |
| sale_price | Selling price |
| profit | Profit earned from the order |

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data loading and processing |
| Pandas | Data manipulation and exploration(understanding data structure) and analysis |
NumPy is mainly used for numerical computations, whereas Pandas provides convenient tools for working with structured, tabular data.
| SQL Server | Relational database for storing data |
| SQL | Querying and analyzing retail data |
| SQLAlchemy | Connecting Python with SQL Server |
| PyODBC | Database connectivity through an ODBC driver |
| Jupyter Notebook | Development and execution environment |

## 5. Project Workflow

### Step 1: Dataset Acquisition

- Downloaded the retail orders dataset from Kaggle.
- Extracted the downloaded ZIP file.
- Loaded the CSV dataset into a Pandas DataFrame.

**Why?**

To bring the raw retail data into Python for exploration and further processing.

### Step 2: Data Exploration

Explored the dataset to understand its structure and contents.

The following operations were performed:

- Viewed the initial records to understand the data.
- Checked the number of rows and columns.
- Examined column names.
- Inspected data types and non-null counts.
- Checked for missing values.
- Generated descriptive statistics for numerical columns.

**Why?**

Data exploration helps us understand the dataset, identify potential data quality issues, and decide what preparation is needed before analysis.

### Step 3: Python–SQL Server Connectivity

Installed and configured the required Python database libraries.

Used SQLAlchemy and PyODBC to establish a connection between Python and Microsoft SQL Server.

Created a database named `RetailDB` in SQL Server and configured the connection using the local SQL Server instance.

**Important concepts:**

- **SQLAlchemy:** Provides a database toolkit and connection interface for Python.
- **PyODBC:** Allows Python applications to communicate with databases through ODBC drivers.
- **ODBC Driver:** Acts as the communication layer between the application and SQL Server.
- **Trusted Connection:** Uses Windows authentication to connect to SQL Server.

**Why?**

Connecting Python with SQL Server allows us to transfer data from a DataFrame into a relational database and perform further analysis using SQL.

### Step 4: Loading Data into SQL Server

Transferred the Pandas DataFrame into a SQL Server table named `df_orders` inside the `RetailDB` database.

During this process:

- Used Pandas database integration functionality.
- Created the SQL table from the DataFrame.
- Avoided inserting the DataFrame index as an additional database column.
- Verified that the records were successfully transferred.

### Step 5: Understanding Data Loading Options

While loading data into SQL Server, explored the three options available for handling an existing table.

| Option | Description |
|---|---|
| Replace | Drops the existing table, recreates it, and inserts the new data |
| Append | Inserts additional records into an existing table |
| Fail | Raises an error if the table already exists |

**Approach followed:**

Used the replace option for the initial data upload.

The append option is useful when new records need to be added to an existing table.

**Important learning:** Repeatedly appending the same complete dataset can create duplicate records.

### Step 6: Database Schema Management

After loading the data, examined the SQL Server table structure and column data types.

Manually adjusted the column data types to make them appropriate for the dataset.

During a subsequent insertion attempt, encountered an invalid column name error because some SQL table column names did not match the corresponding Pandas DataFrame column names.

**How the issue was resolved:**

1. Examined the DataFrame column names.
2. Inspected the SQL Server table schema.
3. Identified the column name mismatch.
4. Corrected the affected SQL column names.
5. Verified the table structure before proceeding.

**Key learning:** The column names and data types in the DataFrame and SQL table must be compatible when inserting records into an existing table.

### Step 7: Data Validation

Verified the uploaded records using SQL Server.

- Checked the records stored in the `df_orders` table.
- Used the SQL record count to validate the upload.
- Compared the SQL Server record count with the original DataFrame size.

**Validation result:** 9,994 records were present in the SQL Server table.

This confirmed that the dataset had been successfully transferred.

## 6. Business Problems to Be Solved

The project aims to answer the following business questions through SQL analysis:

1. What are the total sales and total profit?
2. Which are the top 10 products based on sales?
3. Which product categories generate the highest revenue?
4. Which sub-categories generate the highest and lowest profits?
5. Which regions contribute the most to sales?
6. Which customer segment generates the highest revenue?
7. What is the relationship between discounts and profitability?
8. How do sales change across different months and years?
9. Which states have the highest sales?
10. Which products or sub-categories are generating losses?

These questions help convert transactional data into useful business insights.

## 7. Challenges Faced and Solutions

| Challenge | Solution |
|---|---|
| Connecting Python to SQL Server | Configured SQLAlchemy, PyODBC and the appropriate ODBC driver. |
| SQL Server instance connection issues | Verified the local server instance name and connection settings. |
| Understanding data loading options | Learned the differences between replace, append and fail. |
| SQL column name mismatch | Inspected the DataFrame and SQL table schemas and corrected the mismatched names. |
| Verifying successful data insertion | Compared the number of records in Pandas and SQL Server. |
| Understanding database data types | Examined and adjusted SQL Server column data types. |

## 8. Key Learnings

Through this project, I gained practical experience in:

- Working with real-world retail datasets.
- Loading CSV files into Pandas.
- Exploring and understanding DataFrames.
- Inspecting data types and missing values.
- Connecting Python applications to SQL Server.
- Understanding SQLAlchemy and PyODBC.
- Transferring data from Python into relational databases.
- Managing SQL table schemas and data types.
- Understanding replace, append and fail operations.
- Troubleshooting database connection and insertion errors.
- Validating data after database loading.

## 9. Future Enhancements

- Perform detailed SQL-based business analysis.
- Identify sales and profitability trends.
- Build an interactive Power BI dashboard.
- Generate Excel reports based on SQL analysis.
- Automate data loading and reporting.
- Implement additional data validation and error handling.

## 10. Conclusion

This project demonstrates a basic end-to-end data analytics workflow, starting from raw retail data and transferring it into SQL Server using Python and Pandas.

It helped me understand how Python, Pandas, SQLAlchemy, PyODBC and SQL Server work together in a data analytics workflow.

It also provided practical experience in database connectivity, data loading, schema management, validation and troubleshooting.

## 11. Project Status

| Component | Status |
|---|---|
| Dataset acquisition | Completed |
| Data loading into Pandas | Completed |
| Initial data exploration | Completed |
| Python–SQL Server connectivity | Completed |
| Data loading into SQL Server | Completed |
| Schema correction and validation | Completed |
| Excel reporting | Planned |


---

**Author:** Nitya Gattu

**EXTRAAAA RESOURCE**
# ETL & Retail Sales Analysis Project

This project demonstrates a complete ETL (Extract, Transform, Load) pipeline built using **Python**, **MySQL**, and **SQL** to analyze a retail sales dataset sourced from **Kaggle**.

## Objective

To extract, clean, transform, and load retail sales data and perform SQL-based analysis to uncover key business insights like top-performing products and region-wise sales performance.

---

## Dataset

- Source: [Kaggle Retail Dataset](https://www.kaggle.com/) *(Add actual link if applicable)*
- Format: CSV
- Contents: Sales transactions including product ID, region, sale price, and other details.

---

## Tech Stack

- **Python (Pandas)** – Data cleaning and transformation
- **MySQL Server** – Database storage and querying
- **SQL** – Business logic and analysis
- **Excel** – For initial inspection and output validation

---

## ETL Process

### Extract
- Imported dataset from Kaggle
- Loaded data using Pandas for initial inspection

### Transform
- Cleaned data by:
  - Handling null values
  - Removing duplicates
  - Converting and standardizing data types
  - Creating new metrics like `total_sales`

### Load
- Created database and tables in **MySQL Server**
- Inserted cleaned data into structured tables

---

## Analysis Performed

Used SQL queries to perform multiple business-level analyses:

• Identified the **top 10 highest revenue-generating products**  
• Found the **top 5 best-selling products by region** using CTEs  
• Calculated **overall sales performance** using SQL aggregation

## Outcomes

- End-to-end ETL pipeline implemented from raw data to actionable insights
- Cleaned and normalized real-world dataset
- SQL logic optimized for performance and business clarity
- Hands-on experience in combining Python and SQL for data workflows


