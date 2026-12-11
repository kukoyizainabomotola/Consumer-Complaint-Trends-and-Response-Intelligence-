# Consumer Complaint Trends and Response Dashboard
**AnalystLab Africa - Experience Lab Internship, Week 4 (Data Analytics track)**
Author: Kukoyi Zainab Omotola

## 1. Project overview
This project studies 62,516 consumer complaints about Bank of America (1 May 2017 to 28 Aug 2023), collected by the Consumer Financial Protection Bureau (CFPB). I cleaned the data in Power BI (Power Query), defined KPIs and built a 4-page interactive Power BI dashboard to monitor complaint trends, frequent products and issues, company responses and CFPB forwarding times.

A complaint is an issue reported by a consumer. It does not prove misconduct or a regulatory breach. A recorded company response does not prove a complaint was resolved.

## 2. Business questions covered
Complaint volume over time, products with most complaints, most frequent issues, issues by product, CFPB forwarding interval, company response categories, timely-response percentage, and changes over time. Questions the data cannot answer are listed in section 8.

## 3. Tools
- Power BI Desktop (Power Query for cleaning, DAX measures for KPIs, report pages for the dashboard)
- Source data: Consumer_Complaints.xlsx (sheet "Data") and ConsumerComplaints_DataDictionary.csv

## 4. Folder contents
| File | Purpose |
|---|---|
| `Consumer_Complaints.xlsx` | Original data (not modified) |
| `Consumer_Complaints_Cleaned.csv` | Cleaned dataset |
| `Consumer_Complaints_Project_Report.pdf` | All four documents below combined in one black and white report (sections 1 to 4) |
| `Executive_Summary.pdf` | One-page summary of the project (report section 1) |
| `Data_Cleaning_Log.pdf` | Every cleaning step and decision (report section 2) |
| `KPI_Definitions.pdf` | KPI definitions and calculations, with the DAX measures (report section 3) |
| `Business_Insights_and_Recommendations.pdf` | Findings and recommendations (report section 4) |
| `Complaints_Dashboard.pbix` | Power BI dashboard (4 pages) |
| `screenshots/` | Dashboard pages, Power Query Applied Steps, validation cards |

## 5. How to reproduce (setup)
1. Open Power BI Desktop. Get data > Excel workbook > `Consumer_Complaints.xlsx` > sheet Data > Transform Data.
2. Apply the cleaning steps listed in `Data_Cleaning_Log.pdf` (section 2 of the report). The Applied Steps panel in Power Query records every step.
3. Click Close & Apply, then create the measures described in `KPI_Definitions.pdf` (section 3 of the report).
4. Or open `Complaints_Dashboard.pbix` directly.

## 6. Methodology
- **Data checks:** structure and data types, unique Complaint ID (0 duplicates), duplicate rows (0), missing values, date validity (no complaint received by the company before it was submitted), consistency of category names.
- **Missing values:** Sub-product (7) and Sub-issue (10,858) are labelled "Not specified"; Company public response (2,175) is labelled "No public response recorded"; Timely response? (1,494) is labelled "Not recorded (In progress)". Blank timely values are not treated as No.
- **Standardising:** "Web Referral" merged into "Referral"; "Closed" renamed "Closed (no detail)".
- **New fields:** Year, Month, Month Name, Quarter, Year-Month, Forwarding Interval (days), Long Interval Flag, Timely Valid Flag, Interval Group.
- **Forwarding interval** is Date received minus Date submitted. It is the CFPB forwarding time, not the company's resolution time.
- **Timely %** is the number of Yes divided by the number of Yes plus No. 1,494 in-progress records are excluded and reported separately.
- The original Excel file was never changed.

## 7. Dashboard pages
1. Executive Complaint Overview
2. Product and Issue Analysis
3. Company Response Analysis
4. Complaint Timeline Analysis

Every page has Year and Product filters, clear titles and a short note explaining the KPIs.

## 8. Assumptions and limitations
- Assumption: "Web Referral" and "Referral" are the same channel.
- Assumption: a "long" forwarding interval means more than 7 days. This is my own threshold, chosen because most complaints are forwarded within one day.
- 2017 (from 1 May) and 2023 (to 28 Aug) are partial years, so the year-over-year changes for 2018 and 2023 are not like-for-like.
- All "In progress" records are from 2023, so the 2023 response mix is not directly comparable with earlier years.
- The data has no company resolution date, customer outcome or customer numbers, so resolution time and complaint rates cannot be measured.
- The data does not explain why timely responses fell in 2021.

## 9. Key findings
Full detail is in `Business_Insights_and_Recommendations.pdf` (section 4 of the report: 8 insights and 4 recommendations). In short:
- Complaints rose from 7,872 in 2018 to 12,953 in 2022.
- Checking or savings accounts (39.69%) and credit cards (25.91%) make up about two thirds of complaints.
- "Managing an account" is the most reported issue (15,109 complaints).
- 65.7% of complaints are recorded as closed with explanation, and 1,494 are still In progress (all in 2023).
- Timely response is 96.06% overall but fell to 89.02% in 2021.
- 79.4% of complaints were forwarded by the CFPB on the same day; 2,443 took more than 7 days.

## 10. Validation and testing
The dashboard cards were compared with the expected values below, with all filters cleared. Screenshots of the dashboard cards are in the `screenshots` folder.

| Check | Expected value | Where to see it in the dashboard |
|---|---|---|
| Total complaints | 62,516 | Page 1, Total Complaints card |
| Unique Complaint IDs | 62,516 | Power Query, Complaint ID column distribution |
| Timely response % | 96.06% | Page 1 and Page 3, Timely Response % card |
| Excluded from timely % (In progress) | 1,494 | Page 3, Excluded From Timely card |
| Complaints in progress | 1,494 | Page 1 and Page 3, In Progress card |
| Average forwarding interval | 1.22 days | Page 1 and Page 4, Average Interval card |
| Median forwarding interval | 0 days | Page 4, Median Interval card |
| Complaints over 7 days | 2,443 | Page 4, Intervals Over 7 Days card |
| Complaints in 2021 | 11,149 | Page 4, Annual Complaints chart |

Other checks: the row count stayed at 62,516 after cleaning; no forwarding interval was negative; the Year and Product filters update every page; the timely % leaves out in-progress records.

## 11. Contribution and collaboration
Track: Data Analytics. My contribution: cleaning the data, defining the KPIs, building the 4-page dashboard and writing the insights and recommendations. The definitions used for complaint volume, product, issue, company response, timely-response indicator and forwarding interval are written in `KPI_Definitions.pdf`. The cleaned dataset and these definitions are available to the other tracks (statistics, forecasting and the complaints assistant) so that all tracks work from the same validated numbers.

## 12. Revisions after feedback
No mentor feedback has been received yet. This section will be updated with the changes made after feedback.

## Source
Consumer Complaints on Financial Products and Services, Bank of America (2017-2023). Data provider: Consumer Financial Protection Bureau (CFPB).
