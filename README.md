# Somali Youth Marriage & Socio-Economic Survey

Welcome to the official repository for the **Somali Youth Marriage & Socio-Economic Survey** project. This portfolio project explores why many young Somalis delay marriage, looking at income, housing and the cost of weddings.

---

# 📊 Dashboard Preview

![Somali Youth Survey Dashboard](./Somali_youth_survey_portofolio/Images/Project_Dashboard_Overview.gif)

---

## 📖 The Story Behind This Project
In Somalia, I noticed two things happening together: young people are marrying later, and many of them cannot find work. I wanted to see whether the two are connected. Does having no income keep someone single? Does living with family matter? How much does the cost of a wedding stand in the way?

Real survey data on this topic was not available to me, so I decided to build a dataset that reflects what I see around me, and then analyse it like a real project: from the idea, to the data model, to an interactive dashboard.

## 🗂️ About the Data
> **The data is synthetic (fictional).** I came up with the idea and designed the survey structure and questions. The 200,000 respondent records were generated with the help of an AI tool, and I built the data model and the dashboard myself. The results show what this dataset contains, not facts about real people.

The data follows a **star schema**: one fact table connected to three dimension tables.

| Table | Type | What it holds |
|---|---|---|
| Fact_youth_survey | Fact | One row per respondent (200,000 rows) |
| Dem_Region | Dimension | The respondent's region |
| Dim_SocioEconomic | Dimension | Income bracket, marital status, remittance support, main marriage barrier |
| Dim_Demographics | Dimension | Personal details such as gender and education level |

## ❓ Questions I Wanted to Answer
1. Does income level affect whether a young person is single?
2. Is housing access linked to marital status?
3. What stops single youth from getting married?

## 🔎 What the Dashboard Shows
- **Income:** the lower the income, the more likely a young person is single (61% with no income vs 39% with high income).
- **Housing:** youth living with family are mostly single, while those who own a home rarely are.
- **Barriers:** about **66%** of single youth point to economic reasons (unemployment, wedding cost, low income). Only about **3%** say it is personal choice.
- **Wedding cost gap:** the average wedding budget ($5,836) equals about **31 months** of average income ($186).

## 📁 Dashboard File
The Power BI file (`.pbix`), a full screenshot and the data model details are in the dashboard folder:

🔗 **[Open the Dashboard Folder](./Somali_youth_survey_portofolio/)**

## 📌 Conclusion
In this dataset, being single goes together with low income, living with family and the high cost of weddings. If the same pattern appeared in real data, it would suggest that jobs and lower wedding costs matter most for young people to marry. Because the data is synthetic, these findings show how the dataset was built and should not be read as facts about real people.

## 🛠️ Tools
Power BI · DAX · Data Modeling (star schema)

## 👤 Author
Abdulkadir Nor Salah · [LinkedIn](https://www.linkedin.com/in/abdulkadirnor/) · [GitHub](https://github.com/Abdulnor97)