Project Title and Problem Statement

Project Title: US Airline Flight Delays (2015) - PySpark Data Engineering Mini Project

Problem Statement:
Airline operations produce millions of flight records every year, and real-world datasets often contain missing values, inconsistent formats, and unnecessary columns. The objective of this project is to use Apache Spark with PySpark in Databricks to explore a large real-world flight dataset, validate its schema, check and clean data quality issues, apply meaningful transformations, and save the final processed data in Parquet format for efficient analytical use.


Dataset Description and Source URL

Dataset Name: 2015 Flight Delays and Cancellations (usdot/flight-delays - flights.csv)
Source URL: https://www.kaggle.com/datasets/usdot/flight-delays

This dataset comes from the U.S. Department of Transportation Bureau of Transportation Statistics and tracks domestic commercial flights across the United States in 2015. It includes information about flight dates, airline carrier codes, flight numbers, aircraft tail numbers, origin and destination airports, scheduled and actual departure and arrival times, departure and arrival delays, flight distance, air time, cancellations, diversions, cancellation reasons, and delay cause categories.


Original Dataset Size and Number of Records

Original File Format: CSV (flights.csv)
Original File Size: 592,406,591 bytes (564.96 MB)
Original Number of Records: 5,819,079 rows
Original Number of Columns: 31 columns


Explanation of the Steps Performed

1. Uploaded the flights.csv file to Databricks and set up the input and output volume paths.
2. Verified the uploaded file and its byte size, then read the CSV file with schema inference enabled to inspect column names, total records, total columns, schema, and sample rows.
3. Re-read the CSV file with proper reader options including header enabled, comma separator, empty string as null value, and permissive mode.
4. Configured a corrupt record column to check for malformed or corrupted records across the dataset.
5. Validated the inferred schema, identified columns where inference could lose formatting, created a custom StructType schema, and re-read the CSV file using that schema.
6. Performed data quality checks for null counts, duplicate records, invalid values, unexpected distributions, and descriptive statistics.
7. Applied nine PySpark DataFrame transformations along with grouping, sorting, and a window function for monthly running totals.
8. Handled missing values carefully based on business context and checked duplicate removal before and after deduplication.
9. Validated the final schema, record count, column count, remaining nulls, duplicates, sample records, and summary statistics.
10. Wrote the final cleaned DataFrame to Parquet format using overwrite mode, verified the output directory, and read the Parquet data back to confirm the record count and column count matched.


Description of the Transformations Applied and Their Purpose

1. Selecting and aliasing columns: Kept only the key analytical columns and renamed them to clean lowercase names for easier reading and querying.
2. Calculating speed in miles per hour: Created a speed_mph column using distance and air_time to measure airborne cruise speed.
3. Filtering invalid records: Removed rows with missing flight numbers or non-positive distance so only valid flight operations remained.
4. Creating flight status labels: Used conditional when and otherwise logic to classify each flight as Cancelled, Diverted, or Completed.
5. Creating arrival delay buckets: Grouped arrival delays into Early, On-Time, Moderate, Severe, or Unknown so delay severity can be analyzed easily.
6. Building a date column: Combined year, month, and day into a proper DateType flight_date column using make_date.
7. Adding a data source column: Added a literal dataset_source column to track where the processed data came from.
8. Building a route column: Combined origin and destination airport codes into a readable route string using concat_ws.
9. Standardizing carrier codes: Applied upper and trim on the carrier column so spacing or case differences do not split airline groups.
10. Dropping redundant columns: Removed diverted and flight_day after flight_status and flight_date were created.
11. Aggregations, sorting, and window analysis: Grouped flights by status, month, and carrier to compute counts and delay statistics, and used a window function to calculate the running total of flights across months.


Explanation of Data Quality Checks, Null Handling, and Duplicate Removal

Data Quality Checks:
Checked null counts across all columns and found 6 nulls in SCHEDULED_TIME, 14,721 nulls in TAIL_NUMBER, 86,153 nulls in DEPARTURE_DELAY, 105,071 nulls in ARRIVAL_DELAY and AIR_TIME, and 5,729,195 nulls in CANCELLATION_REASON. Also checked for corrupted records using permissive mode and found 0 corrupted rows. Checked for invalid values such as non-positive distance, air time, and scheduled time, and examined category counts by cancellation status and airline.

Null Handling:
Replaced missing values in cancellation_reason with Not Cancelled using fillna so non-cancelled flights have a clear category when grouping. Delay and air time columns such as dep_delay, arr_delay, air_time, and speed_mph were intentionally left as null for cancelled and diverted flights because replacing them with zero would lower average delay values and distort the analysis.

Duplicate Removal:
Checked total records against unique flight records using dropDuplicates on flight_date, carrier, flight_num, origin, and dest. The count before and after duplicate removal remained consistent, confirming there were no duplicate flight operations to remove after cleaning.


Challenges Faced and How You Resolved Them

1. Losing leading zeros in clock times: When Spark inferred the schema automatically, four-digit clock columns like 0005 were read as integers and lost their leading zeros. This was resolved by defining all clock time columns as StringType in the custom StructType schema.
2. Mixed airport code formats: Some rows in October 2015 contained numeric airport IDs instead of three-letter airport codes. Defining ORIGIN_AIRPORT and DESTINATION_AIRPORT as StringType ensured all rows were read cleanly without type errors.
3. Avoiding bias when handling nulls: Dropping every row with a null value would have removed almost the entire dataset because cancellation_reason is null for all normal flights. This was resolved by filling cancellation_reason with Not Cancelled and keeping unflown delay metrics as null.
4. Slower reads during schema inference: Scanning the 564.96 MB CSV file with inferSchema takes extra time because Spark reads the file twice. Defining a custom StructType schema avoided the extra scan pass.


Final Observations and Conclusions

The 2015 flight delays dataset contained 5,819,079 clean CSV records with 0 corrupted rows and 0 duplicate records, while still presenting realistic data quality challenges such as structural nulls on cancelled flights and mixed airport identifier formats. Applying a custom schema, context-aware null handling, and clear PySpark transformations produced a reliable analytical dataset. Saving the final output in Parquet format is preferred over CSV because Parquet stores data in columns, compresses storage size, preserves exact data types in its metadata, and makes analytical queries much faster.
