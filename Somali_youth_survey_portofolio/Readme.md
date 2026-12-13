# Somali Youth Survey: Power BI Dashboard

This folder holds the Power BI file (`.pbix`) and the dashboard images for the **Somali Youth Marriage & Socio-Economic Survey** project. For the project story, go back to the [main README](../README.md).

> The data is **synthetic (fictional)**. The idea, data model and dashboard are my own work, and the 200,000 records were generated with the help of an AI tool. The results show what this dataset contains, not facts about real people.

## The Dashboard
This short animation shows the dashboard in action. Selecting a region, gender or education level updates every number and chart at once, and **Clear all slicers** returns to the full view.

![Somali Youth Survey Dashboard in action](./Images/Project_Dashboard_Overview.gif)

This image shows the whole dashboard on one page. The top row has the key numbers (respondents, single rate, remittances, income vs wedding budget), and the charts below show the single rate by income, housing and the main barriers to marriage.

![Somali Youth Survey Dashboard full view](./Images/Somali%20Youth%20Dashboard.png)

## Key Numbers
| KPI | Value |
|---|---|
| Total Youth Surveyed | 200K |
| Single Rate | 51.5% |
| Receiving Remittances | 34.7% |
| Avg Monthly Income / Avg Wedding Budget | $186 / $5,836 |

## Data Model
Star schema with one fact table and three dimension tables:

| Table | Type | What it holds |
|---|---|---|
| Fact_youth_survey | Fact | One row per respondent (200,000 rows) |
| Dem_Region | Dimension | The respondent's region |
| Dim_SocioEconomic | Dimension | Income bracket, marital status, remittance support, main marriage barrier |
| Dim_Demographics | Dimension | Personal details such as gender and education level |

## What the Dashboard Shows

### 1. The lower the income, the more likely a young person is single
| Income bracket | Single rate |
|---|---|
| No Income ($0) | 61.0% |
| Low (<$200) | 53.8% |
| Middle ($200-$500) | 42.9% |
| High (>$500) | 38.7% |

### 2. Housing tells a similar story
Youth who live in the family home are mostly single (about 7 in 10). Among those who rent, about 1 in 3 is single, and among those who own a home, fewer than 1 in 10.

### 3. Most barriers are economic
| Main barrier (single youth) | Share |
|---|---|
| Unemployment | 29.94% |
| High Wedding Cost | 28.93% |
| Education | 13.01% |
| Family Responsibility | 11.38% |
| Low Income | 7.05% |
| Career Focus | 6.44% |
| Personal Choice | 3.26% |

Unemployment, wedding cost and low income together make up about **66%** of the barriers.

### 4. The wedding cost gap
The average wedding budget ($5,836) is about **31 months** of the average monthly income ($186).

## How I Built It
- **Data model:** connected the fact table to the three dimension tables, so slicers filter everything correctly.
- **Measures:** I wrote the calculations with DAX. All of them respond to the slicers.

| Measure | What it tells you |
|---|---|
| Total Youth | Number of respondents |
| Single Rate % | Share of respondents who are single |
| Remittance Rate % | Share who receive remittance support |
| Avg Monthly Income | Average monthly income |
| Avg Wedding Budget | Average wedding budget |
| Income vs Wedding Card | One card showing both numbers together |
| Barrier Share % | Among single youth, the share whose main barrier is each category |
| Income_Sort | Helper column that orders income brackets from No Income to High |

- **Design:** one consistent color palette, clear chart titles, and darker colors to highlight the most important bars.

## Limitations
- **The data is synthetic.** The patterns were built into the dataset, so they reflect how it was created, not the real situation.
- **Association, not cause.** Income and housing go together with marital status, but this does not prove one causes the other. Age can influence both.
- **One main barrier per person.** Real life often has more than one reason.

## Next Steps
- Repeat the analysis with real survey data, if available.
- Add age to the analysis and compare men and women.
- Show the results by region on a map.

## Tools
Power BI · DAX · Data Modeling (star schema)

## Author
Abdulkadir Nor Salah · [LinkedIn](https://www.linkedin.com/in/abdulkadirnor/) · [GitHub](https://github.com/Abdulnor97)
