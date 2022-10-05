# Scenario
You are a data analyst working to demonstrate the variance in spending between states’ primary household consumption expenditures. Your director is interested in your team visually displaying: 
* The top household consumption expenditure by each state and year.
* Household consumption expenditure rankings by state, type, spending, and by year.
* Primary category of household consumption expenditure distributions by state and by year.
* Health consumption expenditure rankings by state, type, spending, and by year.

Based on these visualizations, the director believes we will be able to contribute to policy discussions on both the state-level and national perspective by providing state-level and comparisons by state.

In addition, the director wants us to answer the following three questions for 2020: 
* Which five states had the largest health care consumption expenditure distributions?
* How many states had over 50% of their health consumption expenditures due to hospital spending?
* What was the category with the largest health consumption expenditure?

The director would like a variety of data visualizations produced for the team and volunteer UX designers to determine which are the most beneficial for the policy discussions. Additional visualizations beyond one summary file, that the director knows may not answer all the above questions, should be created as appendices.

## About the Company
Wonk Policy is a new non-profit health policy consultancy firm established in 2022. Its mission is to provide ongoing, effective data visualizations that compare large funding and payment mechanisms across states. The “wonks” are volunteers who have a passion to showcase data to help state agencies, other non-profit organizations, academia, and policymakers. 

Wonk Policy’s first goal is to publish a variety of health care metrics to look at how much health care spending is taking away from other needed spending. The request from the director will publish the first data visualization from Wonk Policy; it is imperative the illustrations from this data provide meaningful insight. 

## Data Cleaning Process
This section outlines all of the steps taken to download, clean and transform Policy Wonk’s datasets downloaded from the Bureau of Economic Analysis (BEA).

## Data Chosen
BEA Personal Consumption Expenditures data was chosen as there is data on a state-basis for multiple principal economic categories. As defined by the BEA “personal consumption expenditures (PCE), is the value of the goods and services purchased by, or on behalf of, U.S. residents”. Reviewing the data helps to explain the the share of spending a person spends on discretionary items - e.g., motor vehicles, communications, transportation, etc. It is important to note that PCE does include “expenditures financed by third-party payers on behalf of household goods, such as employer-paid health insurance and medical care financed through government programs.” For purposes of our analysis, we have only considered the “household component” and have exclude the “final consumption expenditures of nonprofit institutions serving households (NPISHs), which otherwise would be included in the total personal consumption expenditures. [BEA Methodology NIPA Handbook, Chapter 5, Updated December 2021](https://www.bea.gov/resources/methodologies/nipa-handbook/pdf/chapter-05.pdf)  
 
### Data Downloaded
BEA data was downloaded from the BEA Regional Data [website ](https://apps.bea.gov/iTable/iTable.cfm?reqid=70&step=1&acrdn=7#reqid=70&step=1&acrdn=7)(based on the Personal Consumption Expenditures by Function (SAPCE4)) as of September 27, 2022. 

SAPCE4 Footnotes
All personal consumption expenditures (PCE) estimates are in millions of current dollars (not adjusted for inflation). Calculations are performed on unrounded data.
(L) Less than $50,000.
Last updated: October 8, 2021-- new statistics for 1997-2020.
Source: Department of Commerce / Bureau of Economic Analysis / Regional Economic Accounts

Since we are analyzing all states, the United States and specific regions, a CSV file focused on all SAPCE file was downloaded ([Regional Economic Accounts: Download; https://apps.bea.gov/regional/downloadzip.cfm](https://apps.bea.gov/regional/downloadzip.cfm)) from “Personal Consumption Expenditures (PCE) by State.
Open Zip File
Select SAPCE4_All_Areas_1997_2020.xlsx (Date modified of 10/8/2021 6:08 AM)
Select SAPCE4_Foonotes Chrome HTML Document (Date modified of 10/5/2021 10:16 AM)

### Clean Data In Tableau Prep
1. Input csv (re-saved as xlsx for run-time) in Tableau Prep
2. Clean Step 1
* Review data for irregularities or items that do not look correct.
* Remove columns not needed
     * IndustryClassificiation
     * Unit
     * GeoFIPS (not using for our purpose)
     * TableName
* Remove notes at end of file (review GeoName field, select Null, and exclude as needed)
* Remove extra spaces in the “Description” Field.
* Using the field “LineCode”, only keep main primary descriptions, with the exception of the sub-categories under Health (Line 37) and Financial Services and Insurance (Line 105). In my analysis, these are the line items kept:

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-4df66bec-7fff-31ca-5fe9-1d30c84df328"><div dir="ltr" style="margin-left:72pt;" align="left">

Line Code | Description
-- | --
1 | Personal consumption expenditures
2 | Household consumption expenditures
3 | Food and beverages
7 | Clothing & related items
18 | Housing, utilities, & fuels
30 | Furnishings & household items
37 | Health
38 | Medical products, appliances, and equipment
39 | Pharmaceutical and other medical products
40 | Pharmaceutical products
41 | Other medical products
42 | Therapeutic appliances and equipment
43 | Outpatient services
44 | Physician services
45 | Dental services
46 | Paramedical services
47 | Home health care
48 | Medical laboratories
49 | Other professional medical services
50 | Hospital and nursing home services
51 | Hospitals
52 | Nursing homes
53 | Transportation
66 | Communication
73 | Recreation
95 | Education
100 | Food services & accommodations
105 | Financial services and insurance
112 | Net health insurance
113 | Medical care and hospitalization
114 | Income loss
115 | Workers' compensation
116 | Net motor vehicle and other transportation insurance
117 | Other goods & services
128 | Net foreign travel & spending

</div></b><!--EndFragment-->
</body>
</html>

3. Pivot data: convert year fields (1997-2020) into one field: “Year”
4. Clean step 2
* Remove Region Field (this was determined to not be needed; thus removed - could be removed in earlier clean step as well).
5. Create two separate steps as we will be making a new financial and health option in the Line and Description Fields.
* New Financial: 
     * Clean step:
          * Create calculated fields for Financial Services, NetHealthInsurance using If/Then statements
          * Create 3 new LOD Fields based on the above; for LOD_Financialservice and LOD_NetHealthInsurance you will keep things Fixed by Year and GeoName.
               * The last LOD created is for LOD_NewFinance=LOD_FinancialServices-LOD_NetHealthInsurance 
     * Aggregate step:
          * Group: Year and GeoName
          * AggregatedFields: LOD_NewFinance
     * Clean step:
          * Create new fields, ensuring you add in a new Description and LineCode field.
* New Health
     Aggregate step:
          Group: Year, GeoName, LineCode (only keep 37 and 112)
          AggregatedFields: Expenditures
     Aggregate step:
          Group: Year and GeoName
          AggregatedFields: Expenditures
     Clean step:
          Create new fields, ensuring you add in a new Description and LineCode field.
Union: back to original clean file.
Clean step
6. Union with New Financial Step
7. Clean Step
8. Create Output as xlsx (hyper file will not load to Tableau Public)
* Saved to C: drive
* Name: Output
### Tableau Set-up
* Connect BEA_PCE and TileGrid Microsoft Excel files to Tableau Public
     * Output file is saved in c drive Tableau Prep Respository
* Select “Cleaned with Data Interpreter”
* Build out worksheets and dashboards. 




