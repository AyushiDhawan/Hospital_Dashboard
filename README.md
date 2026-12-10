# Hospital_Dashboard
This project is an end-to-end data analytics workflow built entirely in Power BI imported an Excel dataset of emergency room visits, cleaned and transformed it in Power Query, built a data model with DAX, and created an interactive dashboard. The goal is to understand patient flow, wait times, satisfaction, referrals and demographics, and to present the findings in a clear, actionable format for decision-making.

# Tools & Technologies

Power BI Desktop: Data import, modelling and dashboard creation

Power Query: Data cleaning and transformation

DAX: Measures, calculated columns and the date table

Microsoft Excel: Source data

# Project Steps

1. Data Loading


Imported the Excel file into Power BI using Power Query

Inspected the structure, data types and column values

2. Data Cleaning (Power Query)

   
Set the correct data types (text, datetime, whole number, true/false).

Created Patient Full Name by combining first initial and last name.

Replaced gender codes with readable values: M to Male, F to Female, NC to Not Confirmed.

Checked that each Patient Id is unique, so patients are not double counted.

Noted that the satisfaction score is blank for most patients, so the average is calculated only over patients who gave a score.

3. Data Modelling & DAX


Created a separate date table so that time-based filtering works properly.

It includes month name, year, month and year, month number, day name and weekday number.

Age Group uses a SWITCH to group ages into 10-year bands (0-9, 10-19 and so on).

Waittime Interval groups the admission hour into two-hour time-of-day slots (00-02, 03-04 ... 23-24).

Used 30 minutes as the wait time target.


4. Dashboard Creation

   
Built an interactive 4-page dashboard.

Added KPI cards, slicers and a page navigation panel.

Used cards, area charts, column and bar charts, donut charts, matrices and a detail table.

5. Insights & Reporting

   
Wrote up the main findings on a Key Takeaways page inside the report.

Highlighted trends, busy periods and areas for improvement.

# How to Run

Prerequisites
Power BI Desktop (free, Windows)

Steps

Clone or download the repository

Open Hospital_Report.pbix in Power BI Desktop

If Power BI cannot find the data, go to Transform data > Data source settings and point it to your local copy of Hospital.xlsx

Use the page navigation panel and slicers to explore the dashboard.

Conclusion

This project shows a complete analytics workflow in Power BI, from raw Excel data to cleaned data, a DAX-based model and an interactive dashboard with written insights.

