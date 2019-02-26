How to use:

company_train.csv contains scraped INC5000 data for the linear model.  By default it includes the years 2007 to 2018.
company_test.csv is the same, but only contains the year 2018.

You may replace either file but they must have the following columns in exact order.

year,rank,city,growth,workers,company,state,revenue,years_on_list,industry,metro,prev_revenue,prev_growth,prev_workers,prev_gdp,prev_cpi

Column Description
year: The year in which the entry occurred.
rank: The rank the company received for the given year.
city: The city in which the company is located.
growth: Percentage revenue growth over a 3-year period (as defined by INC).
workers: Employee count of the company.
company: The name of the company.
state: The abbreviated state in which the company is located.
revenue: The company's revenue (in USD) for the given year.
industry: The category of industry in which the company operates (based on NAICS).
metro: The metropolitan area in which the company is located.
prev_revenue: The previous year of revenue (in USD) for the given company.
prev_growth: Previous year growth rate.
prev_workers: Previous year employee count.
prev_gdp: The US GDP growth rate of the previous year.
prev_cpi: The US CPI growth rate of the previous year.

All data was originally downloaded from data.world (credit to Aurielle Perlmann)

https://data.world/aurielle/inc-5000-2018
https://data.world/aurielle/inc-5000-10-years