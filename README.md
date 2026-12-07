
# Prism Insurance – Power BI Data Analysis

## Project Overview

**Prism Insurance Pvt. Ltd. – Insurance Data Analysis Dashboard** is a Power BI project focused on analyzing insurance policies, premium collections, coverage amounts, claim performance, customer demographics, and customer feedback.

The project provides a consolidated view of insurance operations through interactive dashboards, helping stakeholders understand policy distribution, evaluate claim statuses, identify customer trends, and assess service quality.

The analysis covers insurance metrics across different policy types, customer age groups, genders, and claim statuses, along with qualitative customer feedback.

## Live Power BI Dashboard

Explore the interactive dashboard:

[**View Prism Insurance Power BI Dashboard**](https://app.powerbi.com/links/gIewA9D6YN?ctid=80e8517a-22e7-411f-a9be-edfbbc275d01&pbi_source=linkShare)

---

## Problem Statement

Insurance companies manage large volumes of customer, policy, and claims data. Without proper analysis, it becomes difficult to understand policy performance, monitor claim settlements, identify customer satisfaction issues, and evaluate insurance coverage.

The objective of this project is to analyze insurance data and transform it into meaningful business insights using Power BI.

The dashboard aims to answer the following business questions:

- What is the total premium collected and total coverage amount?
- How are insurance policies distributed between active and inactive categories?
- Which policy types contribute the highest premium amount?
- How are claims distributed across different age groups?
- What is the distribution of rejected, settled, and pending claims?
- How does claim performance vary across different policy types?
- What are customers saying about insurance services, claim processing, and policy coverage?
- Which service areas require improvement based on customer feedback?

---

## Steps Followed

### 1. Data Understanding

- Examined the insurance dataset to understand its structure and available fields.
- Identified important attributes related to customers, policies, premiums, coverage, and claims.
- Reviewed customer feedback records to understand customer experiences and service-related issues.
- Identified key business metrics required for the analysis.

### 2. Data Preparation & Transformation

- Reviewed customer and policy records for consistency.
- Examined missing values, particularly in claim-related fields.
- Checked date fields, including policy dates and claim dates.
- Ensured appropriate data types for numerical, categorical, and date columns.
- Prepared relevant fields for customer segmentation and policy analysis.
- Organized the data for reporting and visualization in Power BI.

### 3. Data Analysis

Analyzed the insurance data across multiple dimensions:

- **Policy Type:** Auto, Health, Home, Life, and Travel.
- **Claim Status:** Pending, Rejected, and Settled.
- **Customer Demographics:** Gender and Age Group.
- **Policy Status:** Active and Inactive.
- **Financial Metrics:** Premium Amount, Coverage Amount, and Claim Amount.
- **Customer Feedback:** Service experience, claim processing, billing, policy transparency, and website accessibility.

### 4. Dashboard Development

Created interactive Power BI visualizations to present the findings in an understandable format.

The dashboard includes:

- KPI Cards for key financial metrics.
- Slicers for Policy Number, Customer ID, and Claim Number.
- Charts for policy distribution and claim analysis.
- Age-group-based claim analysis.
- Policy-type comparison.
- Customer feedback table for qualitative analysis.

---

## Dashboard Analysis

### Page 1: Customer Feedback Analysis

This page presents customer feedback collected from insurance policyholders.

The feedback records provide qualitative insights into customer experiences with different aspects of insurance services.

**Areas of Positive Feedback:**

- Customers appreciated the smooth and efficient claim settlement process.
- Several customers were satisfied with the support provided by customer service representatives.
- Customers appreciated convenient payment options and easy website navigation.
- Positive experiences with policy coverage and available options were frequently mentioned.

**Areas Requiring Improvement:**

- Website accessibility issues affected some customers.
- Some customers reported unclear policy terms and coverage details.
- Premium increases without prior notice created dissatisfaction.
- Long customer service waiting times and insufficient assistance were reported.
- Certain customers experienced billing and claim-processing issues.

**Business Observation:**

Customer satisfaction depends not only on policy coverage but also on service quality, transparent communication, and an efficient claim-processing experience.

The feedback highlights opportunities to improve digital accessibility, customer support, and policy communication.

### Page 2: Insurance Policy & Claims Data

This page displays the underlying insurance records used for the analysis.

It provides a detailed view of customer, policy, and claim-related information.

**Key Attributes Analyzed:**

| Category | Data Attributes |
|---|---|
| Customer Information | Customer ID, Gender, Age, Age Group |
| Policy Information | Policy Number, Policy Type |
| Policy Dates | Year, Quarter, Month, Day |
| Financial Information | Premium Amount, Coverage Amount |
| Claim Information | Claim Number, Claim Date, Claim Amount, Claim Status |
| Policy Status | Active / Inactive |

**Business Purpose:**

- Understand the structure of insurance records.
- Examine relationships between customer, policy, and claim attributes.
- Support detailed filtering and analysis.
- Provide a foundation for the interactive dashboard.

This detailed view helps maintain transparency between the underlying records and the summarized dashboard metrics.

### Page 3: Insurance Performance Dashboard

This page provides an overall view of insurance business performance through financial KPIs, policy distribution, and claim analysis.

#### 1. Key Performance Indicators

| KPI | Total |
|---|---:|
| Total Premium Amount | 5.98M |
| Total Coverage Amount | 600.55M |
| Total Claim Amount | 16.91M |

These indicators provide a high-level understanding of the financial scale of the insurance portfolio.

#### 2. Customer Distribution by Gender

| Gender | Customer Count |
|---|---:|
| Female | 5,001 |
| Male | 5,003 |

**Insight:** The customer distribution is almost equally balanced between male and female policyholders.

#### 3. Premium Amount by Policy Type

| Policy Type | Premium Amount |
|---|---:|
| Travel | 2.48M |
| Health | 1.20M |
| Auto | 0.90M |
| Life | 0.73M |
| Home | 0.60M |

**Insight:**

- Travel insurance contributes the highest premium amount.
- Health insurance is the second-largest contributor.
- Home insurance contributes the lowest premium amount among the five policy categories.

Travel insurance represents a major contributor to the overall premium portfolio.

#### 4. Active vs. Inactive Policies

| Policy Status | Count | Percentage |
|---|---:|---:|
| Active | 5.82K | 58.13% |
| Inactive | 4.18K | 41.87% |
| Total | 10.004K | 100% |

**Insight:**

Approximately 58.13% of policies are active, while 41.87% are inactive.

The significant proportion of inactive policies indicates an opportunity to investigate policy renewals, customer retention, and reasons for policy inactivity.

#### 5. Claim Status Distribution

| Claim Status | Approximate Count |
|---|---:|
| Rejected | 4.4K |
| Settled | 3.4K |
| Pending | 2.3K |

**Insight:**

- Rejected claims represent the largest category.
- Settled claims form the second-largest category.
- Pending claims indicate claims that still require further processing.

The high number of rejected claims makes it important to investigate rejection reasons and evaluate the claim approval process.

#### 6. Claim Amount by Age Group

| Age Group | Claim Amount |
|---|---:|
| Adult | 8.8M |
| Elder | 6.4M |
| Young Adult | 1.7M |

**Insight:**

- Adults contribute the highest claim amount.
- Elder customers represent the second-highest claim amount.
- Young Adults contribute the lowest claim amount.

Age-group segmentation helps understand differences in claim distribution across customer demographics.

#### 7. Policy Type vs. Claim Status Analysis

The matrix compares financial amounts across policy types and claim statuses.

It provides a breakdown of:

- Auto
- Health
- Home
- Life
- Travel

Across the following claim categories:

- Pending
- Rejected
- Settled

**Insight:**

Travel insurance has the highest overall amount in the comparison, followed by Health insurance.

The matrix also helps stakeholders compare the distribution of amounts across different claim statuses and policy categories.

---

## Overall Business Insights

Based on the dashboard analysis, the following observations were identified:

1. **Travel Insurance Dominance:** Travel insurance generates the highest premium amount, making it a significant contributor to the insurance portfolio.

2. **Policy Retention Opportunity:** Around 41.87% of policies are inactive, indicating the need to investigate customer retention and renewal opportunities.

3. **Claim Rejection Concerns:** Rejected claims represent the largest claim-status category, highlighting the importance of understanding rejection reasons and reviewing claim evaluation processes.

4. **Customer Demographics:** The portfolio has an almost equal distribution of male and female policyholders.

5. **Age-Based Claim Distribution:** Adults account for the highest claim amount, followed by elderly customers.

6. **Customer Experience:** Customer feedback indicates positive experiences with claim processing and staff support, but website accessibility, policy transparency, and response times require attention.

7. **Service Improvement Opportunities:** Improving communication, customer support, and digital accessibility can help enhance the overall customer experience.

---

## Conclusion

The Prism Insurance Power BI project transforms insurance policy, financial, claims, and customer feedback data into an interactive business intelligence solution.

The analysis provides visibility into premium contributions, policy activity, claim distribution, customer demographics, and service-related feedback.

By combining quantitative insurance metrics with qualitative customer feedback, the dashboard helps identify operational improvement opportunities and supports more informed business decisions.

---

## Dashboard Screenshots

### Page 1 – Insurance Performance Overview

![Prism Insurance Overview Dashboard](https://raw.githubusercontent.com/Khushi-git-ds/Sales-Analysis/main/Screenshot%202026-12-07%20222051.png)

### Page 2 – Insurance Policy & Claims Data

![Insurance Policy and Claims Data](https://raw.githubusercontent.com/Khushi-git-ds/Sales-Analysis/main/Screenshot%202026-12-07%20222122.png)

### Page 3 – Customer Feedback Analysis

![Customer Feedback Analysis](https://raw.githubusercontent.com/Khushi-git-ds/Sales-Analysis/main/Screenshot%202026-12-07%20222134.png)

---

## Tools & Technologies Used

- **Power BI Desktop** – Dashboard development and data visualization.
- **Power Query** – Data preparation and transformation.
- **DAX** – Measures and calculations for business KPIs.
- **Data Analysis** – Customer segmentation, policy analysis, and claims evaluation.
- **Data Visualization** – KPI Cards, Bar Charts, Donut Charts, Area Charts, Tables, and Interactive Slicers.

---

## Author

**Khushi Baranwal**

- GitHub: [Khushi-git-ds](https://github.com/Khushi-git-ds)
- LinkedIn: [Khushi Baranwal](https://www.linkedin.com/in/khushi-baranwal-307014379/)
