# Healthcare Service Utilisation and Patient Experience Analysis

## Project Overview

This project focuses on analysing healthcare service utilisation and patient experience using data analytics techniques.

The study examines patient attendance patterns, departmental workload, waiting times, consultation duration, patient satisfaction and service outcomes.

A synthetic healthcare dataset containing 3,500 visit records was analysed using Python in Google Colab. The project demonstrates how data analytics can support healthcare service evaluation and evidence-based operational planning.

**Note:** The dataset used in this project is synthetic and does not represent actual hospital records.

## Project Objectives

- Organise and clean healthcare service data.
- Analyse patient attendance and service utilisation patterns.
- Examine waiting times across departments.
- Assess patient satisfaction patterns.
- Compare service delivery across departments and periods.
- Apply descriptive and inferential statistical techniques.
- Develop meaningful visualisations and an interactive dashboard.
- Recommend improvements to healthcare service delivery.

## Dataset Description

The dataset contains 3,500 visit records and 14 variables, covering January to December 2025.

It includes information on:

- Anonymous patient identifiers
- Age group and gender
- Healthcare departments and service types
- Visit dates and visit types
- Arrival and consultation times
- Waiting time and consultation duration
- Patient satisfaction scores
- Service outcomes

Eight departments are represented in the dataset.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly

## Analytical Methods

- Data cleaning and preparation
- Exploratory data analysis
- Descriptive statistics
- Patient attendance and departmental utilisation analysis
- Waiting-time analysis
- Patient satisfaction analysis
- Pearson correlation
- One-way ANOVA
- Tukey HSD post-hoc analysis
- Chi-square test of independence

## Key Findings

- General Outpatient recorded the highest attendance, with 1,029 visits.
- Eye Clinic recorded the lowest attendance, with 166 visits.
- August recorded the highest monthly attendance, with 326 visits.
- Surgery recorded the highest average waiting time, approximately 48.49 minutes.
- Emergency recorded the lowest average waiting time, approximately 12.61 minutes.
- Emergency recorded the highest average satisfaction score, approximately 4.20 out of 5.
- Surgery recorded the lowest average satisfaction score, approximately 3.75 out of 5.
- Waiting time and patient satisfaction showed a negative correlation of approximately -0.29.

## Statistical Analysis

The following statistical results were obtained:

| Statistical Test | Result |
|---|---|
| Waiting time ANOVA | F = 262.249 |
| Satisfaction ANOVA | F = 11.0883 |
| Gender and visit type Chi-square | χ² = 8.7106 |
| Chi-square p-value | 0.0128 |
| Waiting time and satisfaction correlation | r ≈ -0.29 |

The ANOVA tests indicated significant differences across departments. The Chi-square test indicated a significant association between gender and visit type.

## Interactive Dashboard

An interactive healthcare dashboard was developed using Plotly.

The dashboard presents key performance indicators, patient attendance patterns, departmental comparisons, waiting times and satisfaction metrics.

## Recommendations

- Improve patient flow and waiting-time management.
- Review scheduling and workload distribution in departments with longer waiting times.
- Monitor departmental attendance patterns.
- Regularly assess patient satisfaction.
- Use data-driven dashboards to support operational planning.

## Project Limitations

The dataset is synthetic and does not represent actual healthcare facility performance. The findings demonstrate analytical techniques and simulated patterns. Further validation using authorised, anonymised real-world healthcare data is recommended.

## Project Deliverables

- Synthetic healthcare dataset
- Python analysis notebook
- Healthcare service utilisation report
- Interactive healthcare dashboard
- Dashboard image export
- Project presentation

## Author

**[Uche Deborah Chibuife]**

Tech4Youth Data Analytics Programme

**Project 3: Healthcare Service Utilisation and Patient Experience Analysis**
