# Wholesale-Data-Warehouse-Update-Alteryx-Workflow-
This project demonstrates how to use Alteryx to update and maintain a wholesale company's data warehouse by integrating new POS orders and returns data with existing tables. It focuses on merging, cleaning, and transforming orders and customer information to ensure the data warehouse remains accurate and up to date.

## Project Overview
This project simulates a real-world data integration scenario for a wholesale company that sells goods to retailers via a Point of Sale (POS) system. The objective is to extract new transactional data for August 2021 from the POS system, integrate it with existing data warehouse records, and update customer and order information accordingly. The project captures orders, returns, and customer details, ensuring the data warehouse remains current and accurate for reporting and analytics.

## Project Objective
- Merge new POS orders and returns data with existing orders in the data warehouse.
- Flag orders that have been returned in August, regardless of when the order was originally placed.
- Update customer information in the warehouse with their most recent details from August transactions.
- Standardize and transform data formats, including conversion of full US state names to their abbreviations.
- Deliver clean, consistent, and comprehensive datasets in source files (Excel/CSV format).

## How I Did This
- Loaded multiple input datasets including existing warehouse orders, existing customers, new POS orders (August 2021), returns data, and a reference state code mapping.
- Fixed and harmonized data types for all relevant fields (dates, numbers, strings, booleans).
- Removed unnecessary columns and used Alteryx tools (Join, Union, Formula, Select, Unique) to merge and prepare data.
- Implemented conditional logic to flag returned orders whether placed before or during August.
- Updated customer details by joining new POS customer information with existing records, ensuring the latest updates overwrite older data (Slowly Changing Dimension Type 1 approach).
- Used a find-and-replace mechanism to convert full state names to standard 2-letter codes using the reference file.
- Validated outputs by reviewing record counts and checking data consistency.
- Organized workflow into containers for better readability, used annotations, and cached inputs to optimize performance.

## Key Learnings
- How to perform incremental data loads and safely merge new data with existing datasets.
- Handling real-world challenges such as historical returns linked to past orders while managing new order data.
- The importance of data cleansing, type fixing, and schema standardization before merges.
- Implementing Slowly Changing Dimensions (SCD Type 1) for customer profile updates in an ETL process.
- Using lookup/reference data to standardize important fields like state codes.
- Designing modular and maintainable Alteryx workflows with good documentation and annotations.
- Developing a flexible approach to data workflows that can adapt based on business requirements.

---

