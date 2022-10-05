# Final Report
## Introduction
Wonk Policy is a new non-profit health policy consultancy firm established in 2022. Its mission is to provide ongoing, effective data visualizations that compare large funding and payment mechanisms across states. This report summarizes the first data visualizations the “wonks” have published; their goal is to inform policy making and contribute to policy discussions on both the state-level and national perspective by providing state-level and comparisons by state.

## Process
The “wonks” have downloaded data from the Bureau of Economic Analysis (BEA) with the last update as of October 8, 2021. For purposes of this analysis, only data downloaded as of September 27, 2022 will be analyzed. Additional data is expected to be released by the BEA in October 2022; future work will be updated to include the most recent data. 

At the time of this release, data was available for years 1997 through 2020 for all states in the United States, as well as data by regions. There were 7982 rows of data supplied in a “long-format”.

Due to the nature of the file, Tableau Prep was used to clean and aggregate data. There is minimal chance for human error since the data comes from a known, trusted, public data source (the Bureau of Economic Analysis is a federal government agency). The data was cleaned by pivoting data, renaming variables, and combining some variables contained within fields. The full process has been summarized in the “Data Cleaning Process” and subsequent view.

## Analysis
The director was interested in several different data visualizations that could help answer questions (visit https://public.tableau.com/app/profile/michelle.wilson8135 for data visualizations):

* The top household consumption expenditure by each state and year.

     _`State Consumption Expenditures; Appendix G - Share of Top Household Consumption Expenditures`_

* The top household consumption expenditure by each state and year.

     _`State Consumption Expenditures`_

* Household consumption expenditure rankings by state, type, spending, and by year.

     _`Appendix C - Household Consumption Expenditure Rankings by State`_

* Health consumption expenditure rankings by state, type, spending, and by year.

     _`Appendix D - Health Consumption Expenditure Rankings by State`_

* Primary category of household consumption expenditure distributions by state and by year.

     _`Appendix G - Map - Share of Top Household Consumption Expenditure`_


The data was able to solve the following questions. 

* Which five states had the largest health care consumption expenditure distributions?

     _`West Virginia, South Dakota, North Dakota, Michigan, and Kentucky`_

* How many states had over 50% of their health consumption expenditures due to hospital spending?

     _`South Dakota`_

* What was the category with the largest health consumption expenditure spending?

     _`Hospital spending `_


The director had also requested that a variety of data visualizations be produced for the team and volunteer UX designers to determine which are the most beneficial for policy discussions. Additional visualizations beyond one summary file, that the director knows may not answer all the above questions, should be created as appendices.

## Conclusion
The largest share of 2020 household consumption expenditures is for health-related expenditures; primarily for hospital expenditures. 

* Nearly every state spent more than 20% of household consumption expenditures on health-related spending, excluding Utah (19.7%) and Colorado (19.3%). 
* Only five states spent less than 30% of health consumption expenditures on hospital spending (Connecticut, New Jersey, Florida, Tennessee, California). 
* In 2020, only three states (Colorado, Hawaii, and Nevada) had a higher distribution of household consumption expenditure spending on something other than health - housing, utilities and fuel. 
* In 2020, the total aggregate amount spent on health expenditures decreased for all states, for the majority of health consumption expenditure categories and was due to the COVID-19 pandemic. The pandemic significantly impacted household expenditures due to states implementing stay-at-home orders, workplaces requiring staff to work from home, among others. 

In their 2020 news release, the BEA included the following language further explaining the impact: 

_`The PCE by state estimates were impacted by the response to the spread of COVID-19, as governments issued and lifted "stay-at-home" orders. This led to rapid changes in demand and consumers canceled, restricted, or redirected their spending. The U.S. government passed several laws to support and sustain businesses and individuals through the pandemic. The extent to which the funds were spent by individuals is implied in the estimates of personal consumption expenditures. The full economic effects of the COVID-19 pandemic cannot be quantified in the PCE by state estimates because the impacts are generally embedded in source data and cannot be separately identified. [BEA News Release: Personal Consumption Expenditures by State, 2020; October 8, 2021.](https://www.bea.gov/news/2021/personal-consumption-expenditures-state-2020)`_

This is unsurprising given the rate of health care spending growth experienced over the last decade, as found in the 2020 findings from the National Health Consumption Expenditure Accounts (Hartman et. al, National Health Care Spending in 2020: Growth Driven by Federal Spending In Response to the COVID-19 Pandemic; December 15, 2021. https://www.healthaffairs.org/doi/full/10.1377/hlthaff.2021.01763) and from a variety of other state-produced reporting (see: [Massachusetts Cost Drivers Reporting](https://www.mass.gov/news/new-hpc-report-identifies-key-health-care-cost-drivers-and-calls-for-immediate-action-to-confront-pressing-affordability-challenges-facing-the-commonwealth), [Oregon Cost Drivers Reporting](https://www.oregon.gov/oha/OHPB/MtgDocs/Aug-2022-Educational-Webinar-Cost-Trends-Report.pdf), [the Minnesota Department of Health annual health care spending reports](https://www.health.state.mn.us/data/economics/index.html), among others). 

## Recommendations
To continue the mission of Wonk Policy, it will be imperative for the non-profit to dive further into this information to understand how these expenditures vary, if any, on a per capita basis by state and to compare findings alongside other publicly available information from the U.S. Census Bureau. 
* Per capita spending can be created by using annual Census population data published in the "POP-EST charts" [https://www.census.gov/data/tables/time-series/demo/popest/2020s-state-total.html].
* Additional census information, such as selected social, economic, and housing characteristics, can be used from the American Community Survey data; either 1-year or 5-year estimates [https://www.census.gov/programs-surveys/acs/data.html]

In addition, it will be necessary to work with:
* UX designers and key stakeholders to discuss the top data viz to condense data on this website. 
* Create ALL chosen data visualizations to be represented in both desktop, tablet, and phone views.

### Data Visualization and Report Format Ideas: 
* Report format: GitHub format used by Isabella Peel 
* Tree Diagram: Oregon Health Authority. Impact of Health Care Costs on People in Oregon, 2019. April 2022.