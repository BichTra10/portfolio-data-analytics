# Nguyễn Bích Trà | Data Analytics Portfolio

**Accounting & Finance Graduate · Banking Experience · Aspiring Data Analyst**

## 👋 About Me
Welcome to my portfolio. I am an **Accounting and Finance graduate
from the International School, Vietnam National University, Hanoi**,
pursuing opportunities in **Data Analytics and Business Intelligence**.

My professional background includes an **internship at MB Bank
(Military Commercial Joint Stock Bank)** and **one year of experience
as a Personal Banking Officer at TPBank (Tien Phong Commercial
Joint Stock Bank)**.

Working in banking has given me practical exposure to customer needs,
financial products, sales activities, and performance targets.
I am building on this experience with **SQL, Power BI, DAX, and Excel**
to investigate business questions, develop clear dashboards,
and communicate findings with appropriate context.

## 💼 What I Bring to Data Analytics

- **Accounting and finance foundation:** An academic background that
  helps me interpret financial information, understand business
  performance, and pay attention to consistency in reported figures.

- **Practical banking knowledge:** Experience that helps me connect
  analytical questions with retail banking activities, customer
  acquisition, product needs, and commercial priorities.

- **Customer perspective:** Direct customer-facing experience that
  encourages me to consider the needs and circumstances behind
  the numbers when interpreting customer segments.

- **Clear communication:** Experience explaining financial products
  and working toward business targets, which I apply when presenting
  analytical findings and recommendations.

- **Attention to data quality:** A focus on checking figures,
  defining meaningful denominators, and distinguishing observed
  patterns from assumptions before drawing conclusions.

## 🛠️ Technical Skills

| Area | Skills |
|---|---|
| SQL Server | Data validation, joins, CTEs, aggregations, and window functions |
| Power BI | Power Query, data modeling, interactive dashboards, and report formatting |
| DAX | KPI measures, filter context, comparison baselines, and rate calculations |
| Excel | Data preparation, checking, and summary analysis |
| Analytical communication | Business questions, KPI definitions, written insights, and recommendations |

## 📊 Portfolio Focus

My projects follow a practical workflow:
**define the business question → validate the data → analyze with SQL
→ visualize in Power BI → explain findings and limitations**.

## 🎯 Career Interests

I am seeking **Data Analyst Intern and entry-level analytics
opportunities**, particularly in **banking, financial services,
and business operations**.

I aim to contribute practical business understanding, careful analysis,
and clear communication while continuing to develop my technical skills.

## 📂 Featured Projects

<details>
<summary><strong>🏦 Bank Marketing Campaign</strong></summary>

**Domain:** Banking, Marketing Analytics, and Customer Segmentation  
**Tools:** SQL Server, DBeaver, Power BI, DAX  
**Dataset:** UCI Bank Marketing — `bank-additional-full.csv`

A descriptive analytics project examining **41,188 term-deposit marketing
records** from a Portuguese banking institution. The project explores
subscription outcomes, customer segments, contact channels, contact
intensity, previous campaign history, and economic context.

The analysis combines SQL investigation with a **three-page interactive
Power BI report** to identify practical hypotheses for improving
targeting and contact strategies.

#### Project Objectives

- Establish clear performance indicators for term-deposit marketing.
- Identify occupation and age groups with higher subscription rates
  and lower average contact intensity.
- Compare cellular and telephone outcomes after adjusting for
  differences in month and weekday composition.
- Explore contact-count patterns and the trade-offs associated with
  hypothetical contact limits.
- Examine previous campaign outcomes, contact recency, and economic
  conditions to support more informed campaign reviews.

#### My Work

- Imported the source data into SQL Server and checked record counts,
  outcome values, numeric conversions, and special-value handling.
- Preserved unknown categories and treated `pdays = 999` separately
  when analyzing contact recency.
- Used SQL CTEs, conditional logic, aggregations, and window functions
  to investigate five business questions.
- Compared channels within common month-by-weekday groups using
  consistent weights and explicit coverage checks.
- Built contact-limit scenarios to illustrate potential changes in
  contact effort under stated assumptions.
- Created DAX measures for subscription rates, contact intensity,
  comparison baselines, rate gaps, and scenario indicators.
- Developed interactive Power BI visuals and reconciled the main
  dashboard indicators with SQL results.
- Documented findings, interpretation limits, and proposed follow-up
  tests in a separate insights report.

#### Dashboard Pages

1. **Campaign Overview**  
   Overall performance indicators, occupation-by-age segment results,
   and a comparison of contact intensity against subscription rate.

2. **Channel & Contact Strategy**  
   Crude and standardized channel comparisons, subscription rates by
   recorded contact count, and interactive contact-limit scenarios.

3. **History & Economic Context**  
   Previous campaign outcomes, contact-recency groups, and channel
   comparisons against reference rates within the same economic context.

#### Selected Findings

- **Overall performance:** The dataset contains **4,640 subscribed
  records**, representing an overall subscription rate of **11.27%**.
  Average contact intensity was **2.57 contacts per record**.

- **Segment differences:** Retired people aged **65+** had a subscription
  rate of **47.14% across 560 records**, with **1.97 average contacts**.
  Students under 25 recorded **37.83% across 378 records**, with
  **1.89 average contacts**.

- **Channel comparison:** Across **33 comparable month-by-weekday
  groups**, standardized subscription rates were **15.95% for cellular**
  and **8.00% for telephone**. The adjusted gap was **7.95 percentage
  points**, indicating that the examined time composition explained
  little of the observed channel difference.

- **Contact-limit scenario:** A hypothetical three-contact limit
  produced an avoided-contact proxy of **28,044 contacts**, equivalent
  to **26.52% of recorded contacts**. There were **555 subscribed
  records above the limit**; the dataset does not identify when
  those subscriptions occurred.

- **Previous campaign history:** Records with a previous successful
  outcome had a current subscription rate of **65.11% across
  1,373 records**, approximately **5.78 times the overall rate**.

#### Business Recommendations

- Test segment prioritization using both subscription rate and
  contact intensity, alongside the number of eligible records.
- Evaluate channel choices within comparable customer groups and
  time periods.
- Compare alternative contact limits through a prospective trial,
  measuring actual subscriptions and contact effort.
- Investigate previous-success groups as candidates for recontact.
- Review campaign results against their economic-context reference
  before drawing conclusions from the overall average.

#### Analytical Scope

The unit of analysis is a **marketing record**. Unique customers
cannot be confirmed because the dataset does not provide a customer
identifier.

Contact counts are cumulative, and individual call outcomes and
subscription timing are unavailable. Channel and segment differences
are observational associations.

Contact-limit results are scenario estimates. Recommendations are
proposals for further testing; the project does not claim realized
cost savings or a measured increase in subscriptions.

#### Skills Demonstrated

Data validation, SQL analysis, customer segmentation, window functions,
weighted comparisons, scenario analysis, DAX filter context,
interactive dashboard design, and business communication.

**Project materials:** SQL analysis, Power BI report, three-page PDF
dashboard, dashboard screenshots, and detailed insights and recommendations.

[View Project and Supporting Files](./banking-campaign-performance/)

</details>

<details>
<summary><strong>💳 Consumer Loan Risk Analysis</strong></summary>

**Domain:** Consumer Lending and Credit Risk Analytics  
**Tools:** SQL Server, DBeaver, Power BI, DAX  
**Dataset:** Home Credit Default Risk — Kaggle

A descriptive analytics project exploring consumer-loan delinquency
using more than **10 million monthly loan observations**. The analysis
examines overdue contracts, differences across products and acquisition
channels, monthly DPD transitions, cure rates, and applicant-profile
coverage.

DPD stands for **days past due**.

#### Project Objectives

- Describe the delinquency profile of latest-observed Active contracts.
- Compare overdue rates across products and acquisition channels.
- Examine how contracts move between DPD groups in consecutive months.
- Measure next-month cure and completion rates separately.
- Explore income and occupation patterns while assessing profile-data coverage.

#### My Work

- Prepared and validated **10,001,358 monthly POS/Cash loan observations**,
  checking numeric conversions, missing values, and contract-month duplicates.
- Used SQL window functions, including **ROW_NUMBER** and **LEAD**,
  to identify each contract's latest observation and construct
  consecutive-month transitions.
- Joined loan observations with previous-application attributes and
  current application profiles, retaining unmatched cases in coverage checks.
- Created DAX measures with explicit filter context to maintain
  consistent denominators across portfolio, transition, and profile analyses.
- Developed a **three-page Power BI report** with KPI cards,
  a transition matrix, segment comparisons, and coverage indicators.

#### Dashboard Pages

1. **Portfolio Overview**  
   Latest-observed Active contracts, overdue and 91+ DPD counts,
   and overdue-rate comparisons by product and channel.

2. **Roll Rates & Cure**  
   Consecutive-month DPD transitions, cure rates, and completion rates
   from delinquent starting states.

3. **Applicant Profile**  
   Overdue rates by income band and occupation, profile-match coverage,
   and the proportion of unknown occupations.

#### Selected Findings

- Among **236,149 latest-observed Active contracts**, **5,894 were overdue**,
  giving an overdue rate of **2.50%**. There were **923 contracts at 91+ DPD**.
- Among contracts matched to previous applications, overdue rates were
  **2.98% for Consumer loans** and **1.19% for Cash loans**.
- Across **274,968 observed delinquent loan-month pairs**, the next-month
  cure rate was **27.54%**. Cure rates ranged from **45.79% at 1–30 DPD**
  to **1.89% at 91+ DPD**.
- Current application profiles were available for **86.28% of Active contracts**.
  Occupation was unknown for **34.04% of those matched contracts**.

#### Analytical Scope

Contract counts represent loans rather than unique customers.
Historical loan-month pairs can include the same contract multiple times.
Completed is reported separately from cure, and current applicant
attributes are used for descriptive comparisons.

**Skills demonstrated:** Data cleaning, SQL validation, joins,
window functions, aggregation, DAX filter context, dashboard design,
and business interpretation.

**Project materials:** SQL analysis, Power BI report, PDF dashboard,
transition-result data, and written insights and recommendations.

[View Project](./consumer-loan-risk-analysis/) |
[Dashboard PDF](./consumer-loan-risk-analysis/Consumer_Loan_Risk_Analysis.pdf) |
[Power BI Report](./consumer-loan-risk-analysis/Consumer_Loan_Risk_Analysis.pbix) |
[SQL Analysis](./consumer-loan-risk-analysis/analysis.sql) |
[Key Insights](./consumer-loan-risk-analysis/insights.md)

</details>

<details>
<summary><strong>🍔 U.S. Fast-Food Sales & Franchise Performance</strong></summary>

**Domain:** Retail & Food Service  
**Tools:** Power BI, DAX, Microsoft Excel  
**Dataset:** Top 50 Fast-Food Chains in USA (Kaggle)

A business analytics project examining sales performance, store productivity, franchise ownership, and network expansion across 50 major U.S. fast-food chains, representing $248.25 billion in systemwide sales and 158,370 reported stores in 2021.

#### 🎯 Project Objectives

- Identify leading fast-food chains by systemwide sales and average unit sales.
- Examine sales concentration and competitive positioning.
- Evaluate the relationship between store network size and sales performance.
- Compare franchise and company-owned business models.
- Identify expansion and contraction patterns across major chains.
- Develop actionable business recommendations based on analytical findings.

#### 🛠️ My Work

- Prepared and validated chain-level sales and operational data.
- Developed DAX measures to evaluate sales, store productivity, ownership structure, and network growth.
- Derived 2020 store counts from reported 2021 units and net unit changes.
- Identified and documented inconsistencies in store ownership data.
- Designed a two-page interactive Power BI dashboard.
- Translated analytical findings into practical business recommendations.

#### 📊 Dashboard Pages

**Page 1 — Sales & Store Performance**

- Systemwide sales and store productivity KPIs
- Top 10 chains by systemwide sales
- Top 10 chains by average unit sales
- Sales versus store network size
- Sales concentration among leading brands

**Page 2 — Franchise Model & Growth Strategy**

- Franchise ownership and store network KPIs
- Franchise rate by chain
- Store ownership structure
- Store network growth from 2020 to 2021
- Top expanding and contracting chains

#### 🔍 Selected Findings

**1. Sales Concentration & Competitive Positioning**

- The five largest chains account for **44.58%** of total sample sales despite representing only 10% of the analyzed brands.
- McDonald's leads systemwide sales at **$45.96B**, followed by Starbucks at **$24.30B**.
- Together, these two brands contribute approximately **$70.26B**, equivalent to **28.30%** of total sample sales.

These findings demonstrate substantial sales concentration among leading brands, although revenue dominance does not necessarily indicate superior operational productivity.

**2. Store Productivity vs. Network Scale**

- Aggregate sales per store reach **$1.57M**, while the unweighted mean of reported chain-level average unit sales is **$1.86M**.
- Chick-fil-A achieves the highest reported average unit sales at **$6.10M**, followed by Raising Cane's at $4.89M and Krispy Kreme at $4.00M.
- Chick-fil-A's reported AUV is approximately **78% higher** than McDonald's reported AUV of $3.42M.

The comparison highlights that a larger store network does not necessarily generate stronger unit-level sales performance.

**3. Franchise Ownership & Business Models**

- Franchised stores represent **84.10%** of classified stores, compared with 15.90% for company-owned stores.
- Dunkin', Subway, and Dairy Queen operate fully franchised networks in the dataset.
- Starbucks has a franchise rate of approximately **42.1%**, reflecting a different ownership structure.

Differences in franchise ownership may influence procurement arrangements, operational decision-making, and expansion strategies.

**4. Store Network Expansion & Contraction**

- Total reported store count increased from **156,885 to 158,370**, representing net growth of **1,485 stores (+0.95%)**.
- 37 out of 50 chains expanded, equivalent to **74%** of the analyzed brands.
- Despite widespread expansion, aggregate store network growth remained below 1%.

The proportion of expanding chains alone does not fully reflect overall network growth, as the magnitude of store additions and closures also matters.

**5. Impact of Major Chain Contraction**

- Jersey Mike's leads absolute expansion with **246 additional stores**, followed by McDonald's with 244 and Domino's with 205.
- The five largest expanding chains collectively added **1,096 stores**.
- Subway contracted by **1,043 stores**, equivalent to approximately **95.2%** of those combined additions.

This highlights how significant contraction within a large chain can offset expansion among other leading operators.

#### 💡 Business Recommendations

- **Prioritize store productivity:** Evaluate unit-level sales, operating costs, and profitability alongside network size before making expansion decisions.
- **Benchmark operational performance:** Investigate the factors behind high reported average unit sales at chains such as Chick-fil-A and Raising Cane's.
- **Develop ownership-based procurement strategies:** Consider centralized purchasing opportunities for company-owned networks and franchisee purchasing arrangements for franchise-dominated chains.
- **Investigate store contraction:** Analyze geographic performance, customer demand, operating costs, and franchisee profitability to understand store closure patterns.
- **Identify supplier opportunities:** Assess expanding chains as potential procurement customers, considering geographic coverage, product compatibility, and expected profitability.

#### 📌 Analytical Scope

- 50 selected U.S. fast-food chains.
- 2021 systemwide sales and store-level performance.
- Store network changes between 2020 and 2021.
- Sales concentration, unit productivity, franchise ownership, and network growth analysis.
- Data quality validation, including a three-unit discrepancy between reported total stores and classified ownership counts.
- Descriptive analysis rather than causal or profitability assessment.

#### 🧩 Skills Demonstrated

- Power BI Dashboard Development
- DAX Measures & KPI Design
- Data Preparation & Validation
- Sales Concentration Analysis
- Operational Performance Benchmarking
- Franchise Ownership Analysis
- Business Growth Analysis
- Business Insight Generation
- Data Storytelling

**📂 Project Materials:**

- [Dashboard Report (PDF)](fast-food-chain-analysis/Fast_Food_Chains_Analysis.pdf)
- [Business Insights & Recommendations](fast-food-chain-analysis/insights.md)
- [Dataset Source — Kaggle](https://www.kaggle.com/datasets/iamsouravbanerjee/top-50-fastfood-chains-in-usa)

🔗 [**View Project**](fast-food-chain-analysis)

</details>

---

## 🏅 Certificates

- [SQL Certificates](./certificates/) — HackerRank SQL Basic, Intermediate, and Advanced certificates.

- [Microsoft Office Specialist — Excel 2019 Associate](./certificates/mos-excel-2019-associate.png.png) — Microsoft Excel certification.

- [Gemini Certified Educator](./certificates/gemini-certified-educator.png.png) — Google for Education certification in using Google AI in education.
