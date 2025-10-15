# Date-Time-Operations-Performed
This is a comprehensive Jupyter notebook demonstrating various techniques for handling date and time variables in pandas.
# Overview
The notebook works with two datasets:

orders.csv - Contains order data with dates

messages.csv - Contains message data with timestamps

# Date/Time Operations Performed
## For Date Dataframe (orders.csv):
Basic Conversion: Convert string dates to datetime objects

Component Extraction:

Year (date_year)

Month number (month_date)

Day number (day_date)

Month name (month_name)

Day of week (date_dow)

Day name (date of week)

Weekend indicator (date_is_weekend)

Week of year (date_week)

Quarter (Quarter)

Semester (Semester)

Time Elapsed Calculations:

Days since today

Months since today

Using timedelta for precise time differences

# For Time Dataframe (messages.csv):
## Time Component Extraction:

Hour (hour)

Minute (min)

Second (sec)

Time only (Time)

Time Difference Calculations:

Total seconds elapsed

Total minutes elapsed

Total hours elapsed

# Key Techniques Demonstrated
pd.to_datetime() for converting strings to datetime objects

.dt accessor for extracting datetime components

np.where() for conditional column creation

np.timedelta64 for precise time unit conversions

datetime.datetime.today() for current timestamp reference

# Useful Applications
This notebook is excellent for:

Feature engineering for time-series analysis

Preparing data for machine learning models

Analyzing temporal patterns in data

Creating time-based aggregations and groupings

The code is well-structured and shows practical examples of common datetime operations that are essential for data analysis and preprocessing tasks.

