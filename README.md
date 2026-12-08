# Customer Behavior and Marketing Analytics Dashboard

An interactive 3-page Power BI dashboard analyzing 8,068 customers by demographics, spending behavior and customer segments, to help identify high-value groups for targeted marketing.

## Dashboard Preview

| Customer Overview | Spending Behavior | Customer Segmentation |
|---|---|---|
| ![Page 1](page1_overview.png) | ![Page 2](page2_spending.png) | ![Page 3](page3_segmentation.png) |


## Dataset
- **Source:** Customer Segmentation dataset from Kaggle
- **Size:** 8,068 customers
- **Key fields:** ID, Gender, Age, Age_Group, Profession, Work_Experience, Family_Size, Spending_Score (High / Average / Low), Segmentation (A to D)

## Tools Used
- Power BI Desktop
- DAX (custom measures)
- Data cleaning and modeling in Power Query.

## Dashboard Pages

**1. Customer Overview**
KPI cards (total customers, average age, family size, work experience) with distributions by gender, age group and profession.

**2. Spending Behavior**
High, Low and Average spender percentages, plus spending behavior across age groups and professions.

**3. Customer Segment Behavior**
Segment summary table, spending score by segment, and high spender count by segment.

## Key Insights
- Males make up about 55% of customers. The 26-35 and 36-45 age groups are the largest, and Artist is the biggest profession (2,516 customers).
- 60.5% of customers are low spenders and only 15.1% are high spenders. High spenders have an average age of 57.8.
- Lawyers and Executives have the highest share of high spenders, while the 18-25 group is overwhelmingly low spending.
- Segment C has the most high spenders (405) and Segment D the fewest (156), even though D is the largest segment.
- Segments B and C convert best at about 21% high spenders each, while D is only 7%.

## Business Recommendations
- Target premium offers at Lawyers, Executives and the 65+ age group.
- Prioritize Segments B and C for high-value campaigns.
- Build entry-level or budget offers for the 18-25 group and Segment D.

## Skills Demonstrated
Data modeling, DAX measures, KPI design, data visualization, dashboard layout, insight storytelling.

## How to Open
Download `Customer_Analytics.pbix` and open it in Power BI Desktop.

## Author
Nerella Pavithra | https://www.linkedin.com/in/nerella-pavithra-73310b306?utm_source=share_via&utm_content=profile&utm_medium=member_android
