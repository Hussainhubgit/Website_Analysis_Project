1. Project Objective

The goal of this project is to analyze website performance using web analytics data to understand:

User sessions

Engagement rate

Traffic sources (Channel Group)

User activity by date and hour
and to visualize trends for better business insights.

2. Libraries Used

The project uses the following Python libraries:

NumPy – numerical operations

Pandas – data loading, cleaning, and analysis

Matplotlib & Seaborn – data visualization

3. Data Loading

The dataset is loaded from a CSV file using pd.read_csv().

Initial exploration is done using df.head() and df.info().

Purpose:
To understand the structure, columns, and data types.

4. Data Cleaning & Preparation
a. Column Correction

The first row of the dataset is mistakenly treated as data.

It is converted into column headers.

Why:
To fix incorrect column names and make the dataset usable.

b. Date & Time Formatting

The DateHour column is converted into datetime format.

Why:
Datetime conversion allows time-based analysis such as hourly and daily trends.

c. Data Type Handling

Numeric columns are separated to ensure correct data types.

Non-numeric columns like ChannelGroup and DateHour are excluded from conversion.

5. Exploratory Data Analysis (EDA)
a. Descriptive Statistics

df.describe() is used to analyze:

Mean

Minimum & maximum values

Distribution of sessions and engagement metrics

Purpose:
To understand overall website performance.

6. Data Visualization
a. Sessions & Engagement by Channel Group

Grouped data using groupby("ChannelGroup")

Aggregated Sessions and Engaged sessions per user

Bar charts are used for comparison.

Insight:
Shows which traffic sources bring more users and engagement.

b. Hourly Traffic Heatmap

Data grouped by Hour and ChannelGroup

Heatmap created to visualize peak traffic times.

Insight:
Helps identify the best hours for user activity across channels.

c. Time-Series Analysis

Engagement rate and Sessions are grouped by DateHour

Line plot shows trends over time.

Insight:
Helps track performance changes and identify growth or drop patterns.

7. Key Insights Generated

Which channel group drives the highest sessions

Peak user activity hours

Relationship between sessions and engagement rate

Daily/hourly performance trends

8. Conclusion

This project demonstrates:

Strong data cleaning skills

Practical EDA techniques

Effective visual storytelling

Business-focused insights from web analytics data
