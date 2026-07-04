# Excel Data Analytics Dashboard

## Introduction
This is an exploratory project I made in my free time to refresh my Excel skills that I learnt back in 11th grade. The project results in an analysis of top data skills requested by employers. [Data Resources Source](https://github.com/lukebarousse/Excel_Data_Analytics_Course/tree/557feeca9689937f2fa7ee7c773b44381e21acc2/0_Resources/Datasets): This is the source of the raw data used to make the dashboard. 

The questions analysed are:
1. #### Do more skills get you better pay?
2. #### What's the salary for data jobs in different regions?
3. #### What are the top skills of data professionals?
4. #### What's the pay for top 10 data skills?

The skills utilised are:
1. #### Pivot Tables
2. #### Pivot Charts
3. #### Power Pivot
4. #### Power Query
5. #### DAX (Data Analysis Expressions)

## 1. Do more skills mean better pay?
### Feature used: Power Query 

**Extract**
- I first used Power Query to extract data from `data_salary_all.xlsx` and created two queries:

  - First one with all data jobs information
  - Second one with skills for each job ID

**Cleanup**
- Then, I cleaned up each query by changing column types, removing unnecessary columns, eliminatoing specific words, and trimming excess whitespace.

<img width="245" height="413" alt="Screenshot 2026-07-04 125525" src="https://github.com/user-attachments/assets/61c68bca-aa4c-4986-96de-98e075f802a8" />

<img width="248" height="460" alt="Screenshot 2026-07-04 125822" src="https://github.com/user-attachments/assets/1d29ff2a-4ccd-4c95-81ea-14730ee3a26f" />

**Load**
- Both transformed queries were loaded into the workbook, setting the foundation for my subsequent analysis.

<img width="1515" height="644" alt="Screenshot 2026-07-04 131122" src="https://github.com/user-attachments/assets/8b305c5f-f3fb-48ea-a9b1-c985466c01a7" />

<img width="1529" height="649" alt="Screenshot 2026-07-04 131227" src="https://github.com/user-attachments/assets/7c6f7e37-313a-42ea-9622-00afd9e02011" />

**Result**
- We create this chart by loading the query into a pivot table and chart.
<img width="540" height="339" alt="Screenshot 2026-07-04 131903" src="https://github.com/user-attachments/assets/080d5e7b-20f2-4f64-840a-6b1b37e026c1" />

## 2. What's the salary for data jobs in different regions?
### Features: Pivot Tables and DAX


