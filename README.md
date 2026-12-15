## AI Financial & Market Data Analysis
## Project Overview
This project performs exploratory financial and market-data analysis on a daily synthetic dataset covering OpenAI, Google, and Meta from 1 January 2015 to 31 December 2024. Using Python, the notebook examines research and development (R&D) spending, AI revenue, AI revenue growth, annotated AI-related events, and the dataset's recorded stock-impact measure.

The purpose is to explore company-level financial patterns, year-wise trends, correlations among numerical fields, and the stock-impact values associated with event annotations. The results describe the supplied synthetic dataset; they are not verified financial disclosures, actual historical market returns, or investment guidance.
## Objectives
- Compare cumulative R&D spending and AI revenue across the three companies.
- Examine combined annual R&D spending and AI revenue trends from 2015 to 2024.
- Explore daily stock-impact patterns by company.
- Identify the largest recorded stock-impact values and their event labels.
- Review AI revenue-growth patterns by company and over time.
- Examine relationships among R&D spending, AI revenue, revenue growth, stock impact, and year.
## Tools & Libraries
- Python – analysis environment
- Jupyter Notebook – interactive project workflow
- Pandas – data loading, transformation, grouping, and aggregation
- NumPy – numerical computing
- Matplotlib – charts and time-series plots
- Seaborn – statistical visualizations, pair plot, and correlation heatmap
## Dataset
The supplied CSV is Ai_financial_market_daily_realistic_synthetic.csv.
Dataset attribute	Details
Records	10,959
Original columns	7
Companies	OpenAI, Google, Meta
Date range	01 Jan 2015 – 31 Dec 2024
Records per company	3,653 each
Event annotations populated	233
Event values missing	10,726
## Fields
Column	Description in the dataset
Date	Calendar date of the record
Company	Company name: OpenAI, Google, or Meta
R&D_Spending_USD_Mn	R&D spending, expressed in USD millions
AI_Revenue_USD_Mn	AI revenue, expressed in USD millions
AI_Revenue_Growth_%	AI revenue growth measure, as supplied
Event	AI-related event annotation, where present
Stock_Impact_%	Stock-impact measure, as supplied
## Data Cleaning & Preparation
The notebook's preparation steps are limited to the following:
1. Loaded the CSV into a Pandas DataFrame.
2. Converted Date from text to a datetime data type.
3. Created a derived Year column from Date for annual analysis.
4. Created separate company-level DataFrames for OpenAI, Google, and Meta.
5. Grouped and aggregated the data by company, year, and event-related slices for analysis.
Data-quality observations from the supplied CSV: the date, company, and four numeric measures have no missing values; Event is populated for 233 records and blank for 10,726. The notebook retains blank event values rather than imputing them. The supplied CSV contains 0 exact duplicate rows and 0 duplicate Date–Company pairs.

No other imputation, scaling, or outlier-removal procedure is documented in the notebook. Blank Event values should therefore be interpreted as unavailable event annotations, not as a cleaning error that the notebook resolved.

## Exploratory Data Analysis Questions
1. How does cumulative R&D spending compare across OpenAI, Google, and Meta?
2. How does cumulative AI revenue compare across the three companies?
3. How do combined annual R&D spending and AI revenue change from 2015 to 2024?
4. How does the recorded stock-impact measure vary over time for each company?
5. Which dates and event labels coincide with the highest recorded stock-impact values?
6. How does AI revenue growth vary over time and across companies?
7. What event annotations are present, and how frequently do they appear?
8. What relationships are visible among R&D spending, AI revenue, AI revenue growth, stock impact, and year?
9. How do annual maximum stock-impact values vary by company?
## Key Findings
### Cumulative company totals
All amounts below are summed from the supplied data and converted from USD millions to USD billions.
Company	R&D spending (USD bn)	AI revenue (USD bn)
Google	423.34	284.50
Meta	264.53	189.62
OpenAI	26.48	9.46
Combined	714.36	483.58
- Google has the highest cumulative R&D spending and AI revenue in this dataset.
- Meta has the second-highest cumulative totals for both measures.
- OpenAI has lower cumulative totals in the supplied series, but the highest maximum recorded stock-impact value.
### Combined annual trend
- Annual combined R&D spending increases from $49.30bn in 2015 to $98.76bn in 2024 (100.3% increase across the endpoints).
- Annual combined AI revenue increases from $18.62bn in 2015 to $96.31bn in 2024 (417.2% increase across the endpoints).
### Correlation and event observations
- The numerical correlation matrix shows a strong positive association between R&D spending and AI revenue (r = 0.94) in the supplied synthetic records. This is an association, not evidence that one measure causes the other.
- The notebook's event filter contains 24 distinct event labels. Event annotations are sparse relative to the full dataset.
- The highest recorded stock-impact values by company are: OpenAI 18.50%, Google 6.20%, and Meta 7.40%.
- The largest event-labelled value is the OpenAI record labelled GPT-5 release (predicted) at 18.50% on 1 May 2024. Predicted labels are retained exactly as supplied and are not treated as verified historical events.
## Conclusion
The notebook demonstrates a Python-based exploratory workflow for comparing R&D spending, AI revenue, revenue-growth measures, event annotations, and stock-impact values across three companies over a ten-year period. Company-level aggregation, annual trend analysis, event filtering, and correlation visualizations provide a structured view of patterns in the supplied dataset.

Because the source file is explicitly a synthetic dataset, its values and event labels should be used for analytical practice and portfolio demonstration only. They should not be presented as actual company financial statements, real stock-market returns, or a basis for investment decisions. The project is an exploratory analysis; it does not build a forecasting model or establish causal event effects.
### Project files
- AI Financial & Market Data Analysis.ipynb – analysis notebook
- Ai_financial_market_daily_realistic_synthetic.csv
- Project Report
## Author
  ## Shreeraam Sivaraman
