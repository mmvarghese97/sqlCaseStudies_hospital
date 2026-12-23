# sqlCaseStudies_hospital


Hospital Patient Visits: SQL Data Cleaning and Analysis

Cleaning and analysis of 16,543 hospital visits from January 2020 to June 2025, using PostgreSQL. The visits cover 2,429 patients, 200 doctors and 33 departments, and arrive split across four yearly tables that need to be cleaned and combined first.

Tools: PostgreSQL, pgAdmin

Data model

A star schema with one fact table (patient visits) and six dimension tables: patient, doctor, department, diagnosis, treatment and payment method.

Data cleaning
Combined first and last names, fixed capitalisation and removed extra spaces
Standardised gender values (M, Male, F, Female) and labelled the rest Unknown
Split a single CityStateCountry column into city, state and country
Removed patients with no first name and departments with no category
Merged four yearly visit tables into one patient_visits table

Questions answered
How do revenue and visits compare by department and payment method?
How does the average bill change by patient age group?
Which departments have the best satisfaction scores and shortest waits?
Are there more visits on weekdays or weekends?
How have visits grown month by month?
Which doctor has the highest satisfaction score, with more than 100 visits?
What is the most common treatment for each diagnosis?

Key findings
Visits are spread evenly through the week. Weekends account for 28% of visits (4,701 of 16,543), about what two days out of seven would give.
Patients wait 56.5 minutes on average, and the average satisfaction score is 3.62.
Doctor D013 has the highest satisfaction score among doctors with more than 100 visits, at 3.75.

SQL skills used
Text cleaning: REGEXP_REPLACE, INITCAP, TRIM, SPLIT_PART
UNION ALL to combine tables
Window functions: RANK, running totals with SUM() OVER
Common table expressions (CTEs), HAVING and multi-table joins
Primary and foreign keys
