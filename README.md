# cyclistic-bike-share-analysis
Data Analytics project analyzing 6.3M+ bike-sharing trips using Python to identify rider behavior patterns and provide business recommendations.



🚲 Cyclistic Bike-Share Analysis

Google Data Analytics Case Study | Data Analytics Portfolio Project

📌 Project Overview

This project analyzes bike-share trip data to understand how annual members and casual riders use Cyclistic bikes differently.

The goal is to identify usage patterns, understand customer behavior, and provide data-driven marketing recommendations to help convert casual riders into annual members.

The analysis was conducted using Python and its data analysis and visualization libraries.

---

🎯 Business Task

How do annual members and casual riders use Cyclistic bikes differently?

The analysis focuses on answering the following questions:

- Which rider category generates the most trips?
- How do average and median ride durations differ?
- Which days of the week have the highest ride activity?
- What are the busiest hours of the day?
- Which months experience the highest demand?
- What marketing strategies could encourage casual riders to become annual members?

---

📂 Dataset

The project uses historical Divvy bike-share trip data.

Data source:
"Divvy Trip Data – Official Data Archive" (https://divvy-tripdata.s3.amazonaws.com/index.html)

The dataset includes information such as:

- Ride ID
- Bike type
- Start and end timestamps
- Start and end station details
- Geographic coordinates
- Rider category ("member" or "casual")

The original CSV files are not included in this repository because of their size. Users can access the data through the official source above.

---

🛠️ Tools & Technologies

Tool| Purpose
Python| Data analysis and processing
Pandas| Data cleaning and manipulation
NumPy| Numerical operations
Matplotlib| Data visualization
Seaborn| Statistical visualization
Jupyter Notebook| Interactive analysis
Visual Studio Code| Development environment

---

🧹 Data Cleaning & Preparation

The following steps were performed:

1. Combined the monthly CSV files into one dataset.
2. Inspected the dataset structure and data types.
3. Checked for missing values.
4. Calculated ride duration in minutes.
5. Removed records with non-positive ride durations.
6. Identified and removed 35 duplicate records.
7. Created additional time-based columns:
   - "day_of_week"
   - "month"
   - "start_hour"
   - "ride_date"
8. Reviewed missing station information and geographic coordinates.

Missing station details and a small number of end-coordinate values were retained because they were not required for the main analysis.

Final cleaned dataset: 6,386,033 rides.

---

📊 Key Findings

1. Ride Distribution

Rider Type| Total Rides| Percentage
Casual| 2,268,009| 35.52%
Member| 4,118,024| 64.48%
Total| 6,386,033| 100%

Annual members account for approximately 64.48% of all recorded rides.

2. Ride Duration

Rider Type| Average Duration| Median Duration
Casual| 19.93 minutes| 10.67 minutes
Member| 12.18 minutes| 8.47 minutes

Casual riders tend to take longer trips than annual members.

3. Day-of-Week Patterns

- Member ride volume is strongest on weekdays, with Tuesday showing the highest activity.
- Casual ride volume increases during weekends.
- Saturday is the busiest day for casual riders in the supplied analysis.

4. Hourly Usage Patterns

- Both rider categories reach their highest hourly demand at approximately 5:00 PM (17:00).
- Members also show a pronounced morning peak around 8:00 AM (08:00).
- Casual demand rises during the afternoon and remains strong into the evening.

5. Monthly Trends

The monthly visualization indicates strong seasonal activity:

- Casual rides reach their highest plotted level in July 2026.
- Member rides reach their highest plotted level in August 2026.
- Both groups show high activity during the summer period.

Note: The supplied monthly chart displays November 2025 through November 2026. The exact reporting period should be verified against the original source files before treating this as a strictly defined 12-month analysis.

---

📈 Data Visualizations

The project includes four visualizations:

1. Monthly Rides by Rider Type

🚲 Cyclistic Bike-Share Analysis

Google Data Analytics Case Study | Data Analytics Portfolio Project

📌 Project Overview

This project analyzes bike-share trip data to understand how annual members and casual riders use Cyclistic bikes differently.

The goal is to identify usage patterns, understand customer behavior, and provide data-driven marketing recommendations to help convert casual riders into annual members.

The analysis was conducted using Python and its data analysis and visualization libraries.

---

🎯 Business Task

How do annual members and casual riders use Cyclistic bikes differently?

The analysis focuses on answering the following questions:

- Which rider category generates the most trips?
- How do average and median ride durations differ?
- Which days of the week have the highest ride activity?
- What are the busiest hours of the day?
- Which months experience the highest demand?
- What marketing strategies could encourage casual riders to become annual members?

---

📂 Dataset

The project uses historical Divvy bike-share trip data.

Data source:
"Divvy Trip Data – Official Data Archive" (https://divvy-tripdata.s3.amazonaws.com/index.html)

The dataset includes information such as:

- Ride ID
- Bike type
- Start and end timestamps
- Start and end station details
- Geographic coordinates
- Rider category ("member" or "casual")

The original CSV files are not included in this repository because of their size. Users can access the data through the official source above.

---

🛠️ Tools & Technologies

Tool| Purpose
Python| Data analysis and processing
Pandas| Data cleaning and manipulation
NumPy| Numerical operations
Matplotlib| Data visualization
Seaborn| Statistical visualization
Jupyter Notebook| Interactive analysis
Visual Studio Code| Development environment

---

🧹 Data Cleaning & Preparation

The following steps were performed:

1. Combined the monthly CSV files into one dataset.
2. Inspected the dataset structure and data types.
3. Checked for missing values.
4. Calculated ride duration in minutes.
5. Removed records with non-positive ride durations.
6. Identified and removed 35 duplicate records.
7. Created additional time-based columns:
   - "day_of_week"
   - "month"
   - "start_hour"
   - "ride_date"
8. Reviewed missing station information and geographic coordinates.

Missing station details and a small number of end-coordinate values were retained because they were not required for the main analysis.

Final cleaned dataset: 6,386,033 rides.

---

📊 Key Findings

1. Ride Distribution

Rider Type| Total Rides| Percentage
Casual| 2,268,009| 35.52%
Member| 4,118,024| 64.48%
Total| 6,386,033| 100%

Annual members account for approximately 64.48% of all recorded rides.

2. Ride Duration

Rider Type| Average Duration| Median Duration
Casual| 19.93 minutes| 10.67 minutes
Member| 12.18 minutes| 8.47 minutes

Casual riders tend to take longer trips than annual members.

3. Day-of-Week Patterns

- Member ride volume is strongest on weekdays, with Tuesday showing the highest activity.
- Casual ride volume increases during weekends.
- Saturday is the busiest day for casual riders in the supplied analysis.

4. Hourly Usage Patterns

- Both rider categories reach their highest hourly demand at approximately 5:00 PM (17:00).
- Members also show a pronounced morning peak around 8:00 AM (08:00).
- Casual demand rises during the afternoon and remains strong into the evening.

5. Monthly Trends

The monthly visualization indicates strong seasonal activity:

- Casual rides reach their highest plotted level in July 2026.
- Member rides reach their highest plotted level in August 2026.
- Both groups show high activity during the summer period.

Note: The supplied monthly chart displays November 2025 through November 2026. The exact reporting period should be verified against the original source files before treating this as a strictly defined 12-month analysis.

---

📈 Data Visualizations

The project includes four visualizations:

1. Monthly Rides by Rider Type

"Monthly Rides" (visualizations/monthly_rides.png)

Shows monthly ride volume for casual riders and annual members, highlighting seasonal demand and summer peaks.

2. Average Ride Duration by Day and Rider Type

"Average Ride Duration" (visualizations/average_ride_duration.png)

Compares average ride duration across the days of the week.

3. Number of Rides by Day of Week and Rider Type

"Rides by Day" (visualizations/rides_by_day.png)

Highlights differences in weekday and weekend usage patterns.

4. Number of Rides by Hour of Day

"Rides by Hour" (visualizations/rides_by_hour.png)

Shows hourly demand patterns and identifies the busiest periods.

---

💡 Business Recommendations

Based on the findings, the following strategies are recommended:

1. Convert Frequent Casual Riders into Members

Identify casual riders with repeated usage patterns and encourage them to purchase annual memberships through targeted offers, trial periods, or introductory discounts.

2. Focus on Weekend Marketing

Since casual riders show stronger weekend activity, introduce weekend-focused campaigns that communicate the convenience and potential value of annual membership.

3. Launch Seasonal Membership Campaigns

Increase marketing efforts before and during the summer months, particularly around July and August, when ride activity is highest in the supplied monthly visualization.

4. Use Time-Based Marketing

Use the observed morning and evening peaks to test commute-oriented campaigns for members and afternoon or weekend campaigns for casual riders.

5. Measure Campaign Performance

Track conversion rates, membership renewals, customer acquisition costs, and customer lifetime value to evaluate the effectiveness of marketing campaigns.

Important business insight: Members take shorter rides on average but generate more trips overall. Ride duration alone should not be used to determine customer value. Membership revenue, retention, and profitability should also be considered.

---

📁 Repository Structure

cyclistic-bike-share-analysis/
cyclistic-bike-share-analysis/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── cyclistic_analysis.ipynb
│
├── visualizations/
│   ├── average_ride_duration.png
│   ├── rides_by_day.png
│   ├── rides_by_hour.png
│   └── monthly_rides.png
│
├── reports/
│   └── final_report.pdf
│
└── data/
    └── README.md

---

⚙️ How to Run the Project

1. Clone the Repository

git clone https://github.com/engabdullahomarbawazir/cyclistic-bike-share-analysis.git

2. Navigate to the Project Directory

cd cyclistic-bike-share-analysis

3. Install Dependencies

pip install -r requirements.txt

4. Download the Dataset

Download the required trip data files from the official Divvy data archive and follow the instructions in "data/README.md".

5. Run the Notebook

Open the Jupyter Notebook:

notebooks/cyclistic_analysis.ipynb

Run the notebook cells in order to reproduce the analysis.

---

📄 Final Report

The complete project report is available here:

""reports/final_report.pdf"" (reports/final_report.pdf)

It contains the project introduction, business task, dataset description, data preparation, analysis, findings, visualizations, recommendations, and conclusion.

---

⚠️ Limitations

- The analysis focuses on trip records and does not include customer demographic information.
- Revenue, membership acquisition costs, and customer lifetime value were not available.
- The findings describe observed patterns and do not establish causal relationships.
- The monthly reporting period should be reconciled with the original source files before final publication.

---

👨‍💻 Author

Abdullah Omar Bawazir

Electronics & Telecommunications Engineer | Data Analytics | Python

This project was developed as part of a data analytics portfolio to demonstrate practical skills in data cleaning, exploratory data analysis, visualization, and business recommendations.

---

⭐ Acknowledgment

Thanks to the Google Data Analytics Certificate case-study materials and the Divvy trip-data archive for providing the context and data used in this project.
