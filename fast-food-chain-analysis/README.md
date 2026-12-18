# 🍔 U.S. Fast-Food Sales & Franchise Performance

**Power BI | DAX | Microsoft Excel**

---

## 📌 Project Overview

The U.S. fast-food industry features diverse business models, ranging from large franchise-driven networks to high-performing restaurant chains with smaller store footprints.

This project analyzes the business performance of 50 major U.S. fast-food chains, representing $248.25 billion in systemwide sales and 158,370 reported stores in 2021.

The analysis focuses on four business dimensions:

- Sales concentration and competitive positioning
- Store productivity and operational performance
- Franchise ownership and business models
- Store network expansion and contraction

Rather than evaluating business performance solely through revenue or store count, this project combines multiple operational indicators to develop a more comprehensive understanding of business performance and growth.

---

## 🎯 Business Objectives

- Identify the leading fast-food chains by systemwide sales.
- Evaluate store productivity through average unit sales.
- Measure sales concentration among major brands.
- Examine the relationship between store network size and sales performance.
- Compare franchise and company-owned business models.
- Identify the strongest expanding and contracting chains.
- Translate analytical findings into practical business recommendations.

## 📚 Dataset Overview

| Attribute | Description |
|---|---|
| Dataset | Top 50 Fast-Food Chains in USA |
| Industry | Retail & Food Service |
| Geographic Scope | United States |
| Total Records | 50 chains |
| Sales Reporting Period | 2021 |
| Store Growth Period | 2020–2021 |
| Data Granularity | Chain-level |

### Dataset Variables

| Variable | Description |
|---|---|
| Fast-Food Chains | Restaurant chain name |
| U.S. Systemwide Sales | Total systemwide sales in USD millions |
| Average Sales per Unit | Reported average unit sales in USD thousands |
| Franchised Stores | Number of franchised locations |
| Company Stores | Number of company-owned locations |
| 2021 Total Units | Total reported store count in 2021 |
| Total Change in Units from 2020 | Net change in store count from 2020 |

---

## 🛠️ Analytical Workflow

### 1. Data Preparation & Validation

- Reviewed the dataset structure and numerical data types.
- Validated sales figures and store ownership counts.
- Compared total reported stores with classified ownership counts.
- Identified and documented source data discrepancies.
- Standardized the interpretation of sales units and store counts.

### 2. KPI Development

Developed analytical measures to evaluate:

- Total systemwide sales
- Total chains and stores
- Aggregate sales per store
- Mean reported chain-level AUV
- Top five sales concentration
- Franchise ownership rate
- Net unit growth and growth rate
- Expanding and contracting chains

### 3. Dashboard Development

Designed a two-page Power BI report to communicate sales performance, store productivity, ownership structures, and business growth patterns.

### 4. Business Analysis & Recommendations

Compared performance across chains, identified operational differences, and translated analytical findings into relevant business recommendations.

---

## 📈 Overall Performance

| Key Performance Indicator | Result |
|---|---:|
| Total Chains | **50** |
| Total Systemwide Sales | **$248.25B** |
| Total Reported Stores | **158,370** |
| Aggregate Sales per Store | **$1.57M** |
| Mean Reported Chain AUV | **$1.86M** |
| Top 5 Sales Share | **44.58%** |
| Franchised Stores | **133,198** |
| Company-Owned Stores | **25,175** |
| Franchise Rate | **84.10%** |
| 2020 Total Stores | **156,885** |
| Net Unit Growth | **+1,485** |
| Unit Growth Rate | **+0.95%** |
| Expanding Chains | **37** |
| Contracting Chains | **13** |

---

## 📊 Dashboard Preview

### Page 1 — Sales & Store Performance

![Sales and Store Performance](01_sales_store_performance.png)

**Dashboard Components:**

- Total sales and store productivity KPIs
- Top 10 chains by systemwide sales
- Top 10 chains by average unit sales
- Sales versus store network size
- Sales concentration among leading brands

**Analytical Purpose:**

Evaluate competitive positioning and determine whether large store networks are associated with stronger sales performance and unit-level productivity.

### Page 2 — Franchise Model & Growth Strategy

![Franchise Model and Growth Strategy](02_franchise_growth_strategy.png)

**Dashboard Components:**

- Franchise ownership and network growth KPIs
- Franchise rate by chain
- Store ownership structure
- Store network growth between 2020 and 2021
- Top expanding and contracting chains

**Analytical Purpose:**

Examine differences in ownership models, assess expansion strategies, and identify chains that contributed most significantly to network growth or contraction.

---

## 🔍 Detailed Analysis & Key Findings

### 1. Sales Concentration & Competitive Positioning

| Chain | Systemwide Sales |
|---|---:|
| McDonald's | $45.96B |
| Starbucks | $24.30B |
| Chick-fil-A | $16.70B |
| Taco Bell | $12.60B |

**Key Findings:**

- Total systemwide sales across the 50 chains reach **$248.25B**.
- The five largest chains account for **44.58%** of total sample sales despite representing only 10% of the analyzed brands.
- McDonald's leads systemwide sales at **$45.96B**, followed by Starbucks at **$24.30B**.
- Together, these two brands generate approximately **$70.26B**, representing **28.30%** of total sample sales.

**Business Interpretation:**

Sales performance is concentrated among a relatively small number of leading brands.

Large restaurant chains may offer substantial commercial opportunities due to their network scale and customer reach. However, revenue dominance alone does not establish profitability or operational efficiency.

These findings reflect concentration within the selected dataset rather than market share across the entire U.S. fast-food industry.

### 2. Store Productivity vs. Network Scale

| Chain | Reported Average Unit Sales |
|---|---:|
| Chick-fil-A | $6.10M |
| Raising Cane's | $4.89M |
| Krispy Kreme | $4.00M |
| McDonald's | $3.42M |

**Key Findings:**

- Aggregate sales per store across the sample reach approximately **$1.57M**.
- The unweighted mean of reported chain-level average unit sales reaches **$1.86M**.
- Chick-fil-A records the highest reported average unit sales at **$6.10M**.
- Chick-fil-A's reported AUV is approximately **78% higher** than McDonald's reported AUV of $3.42M.

**Business Interpretation:**

McDonald's leads total systemwide sales, while Chick-fil-A demonstrates stronger reported sales productivity at the individual-unit level.

This highlights an important distinction between business scale and store productivity.

The difference between aggregate sales per store and the mean reported chain AUV also illustrates why KPI definitions and weighting methods must be considered when comparing business performance.

**Business Implication:**

Expansion decisions should consider sales productivity, customer demand, operating costs, and store-level profitability rather than relying entirely on the number of locations.

### 3. Franchise Ownership & Business Models

| Ownership Type | Store Count | Share |
|---|---:|---:|
| Franchised Stores | 133,198 | 84.10% |
| Company-Owned Stores | 25,175 | 15.90% |

**Key Findings:**

- Franchising accounts for **84.10%** of all classified stores.
- Dunkin', Subway, and Dairy Queen operate fully franchised networks in the supplied dataset.
- Starbucks has a franchise rate of approximately **42.1%**, reflecting a substantially different ownership model.

**Business Interpretation:**

Although franchise ownership dominates the overall store structure, individual chains adopt different operational and ownership strategies.

Franchise-dominated networks may involve different purchasing arrangements and decision-making structures compared with company-owned stores.

Ownership structure should therefore be considered when evaluating supplier relationships, business development opportunities, and expansion strategies.

### 4. Store Network Expansion & Contraction

| Growth Indicator | Result |
|---|---:|
| Total Stores in 2020 | 156,885 |
| Total Stores in 2021 | 158,370 |
| Net Unit Growth | +1,485 |
| Growth Rate | +0.95% |
| Expanding Chains | 37 |
| Contracting Chains | 13 |

**Key Findings:**

- Total reported store count increased by **1,485 units**, representing growth of **0.95%**.
- 37 out of 50 chains expanded, equivalent to **74%** of the analyzed brands.
- Despite widespread expansion, aggregate network growth remained below 1%.

**Business Interpretation:**

The proportion of expanding chains suggests that expansion was widespread across the sample.

However, the relatively low aggregate growth rate indicates that contractions elsewhere offset a substantial portion of store additions.

The number of expanding brands should therefore be evaluated alongside absolute unit growth to avoid overstating overall business expansion.

### 5. Impact of Major Chain Contraction

| Chain | Net Unit Change |
|---|---:|
| Jersey Mike's | +246 |
| McDonald's | +244 |
| Domino's | +205 |
| Taco Bell | +203 |
| Chipotle | +198 |
| Subway | -1,043 |

**Key Findings:**

- Jersey Mike's records the largest absolute expansion, adding **246 stores**.
- The five largest expanding chains collectively added **1,096 stores**.
- Subway alone contracted by **1,043 stores**, equivalent to approximately **95.2%** of the combined additions from these five chains.

**Business Interpretation:**

Significant contraction within a large restaurant chain can substantially offset expansion among other major operators.

However, store closures should not automatically be interpreted as business failure. They may reflect network optimization, strategic restructuring, market conditions, or other factors that require additional data to evaluate.

---

## 💡 Business Recommendations

### 1. Prioritize Unit-Level Productivity

Evaluate store productivity alongside total sales and network size.

Before making expansion decisions, businesses should consider:

- Average unit sales
- Operating costs and margins
- Customer demand
- Store-level profitability
- Geographic market potential

### 2. Benchmark High-Performing Chains

Investigate the factors associated with high reported average unit sales at chains such as Chick-fil-A and Raising Cane's.

Potential areas for further analysis include restaurant formats, pricing strategies, customer traffic, and operational processes.

### 3. Develop Ownership-Based Procurement Strategies

For franchise-dominated chains, investigate franchisee purchasing arrangements and decision-making authority.

For company-owned networks, evaluate centralized procurement opportunities and the potential for consolidated supplier partnerships.

### 4. Investigate Drivers of Store Contraction

Conduct deeper analysis of contracting chains using:

- Geographic performance
- Same-store sales
- Local customer demand
- Operating and rental costs
- Franchisee profitability

These additional indicators would help distinguish strategic network optimization from underperformance.

### 5. Identify Opportunities Among Expanding Operators

Expanding chains may generate additional demand for food ingredients, inventory, and distribution services.

Potential supplier opportunities should be evaluated based on:

- Geographic coverage
- Purchasing arrangements
- Product category compatibility
- Estimated customer profitability

---

## 📐 KPI Methodology

| KPI | Calculation |
|---|---|
| Aggregate Sales per Store | Total Systemwide Sales / Total Reported Stores |
| Mean Reported Chain AUV | Average of Reported Chain-Level AUV |
| Top 5 Sales Share | Sales of Top 5 Chains / Total Sample Sales |
| Franchise Rate | Franchised Stores / Total Classified Stores |
| 2020 Store Count | 2021 Total Units - Net Unit Change |
| Net Unit Growth | 2021 Total Units - 2020 Total Units |
| Unit Growth Rate | Net Unit Growth / 2020 Total Units |
| Expanding Chains | Count of Chains with Positive Unit Change |
| Contracting Chains | Count of Chains with Negative Unit Change |

### Important KPI Distinction

Aggregate sales per store and mean reported chain-level AUV use different calculation methods.

Aggregate sales per store divides total systemwide sales by total reported stores, while mean reported chain AUV gives equal weight to each chain's reported AUV.

These indicators should not be treated as interchangeable.

---

## 🔎 Data Quality & Validation

A discrepancy was identified between reported total store counts and classified ownership counts.

| Data Quality Indicator | Result |
|---|---:|
| Franchised Stores | 133,198 |
| Company-Owned Stores | 25,175 |
| Total Classified Stores | 158,373 |
| Total Reported Stores | 158,370 |
| Difference | 3 |

The discrepancy originates from Popeyes Louisiana Kitchen, where classified ownership counts total 2,757 stores while reported total units equal 2,754.

The original source values are preserved rather than making an unsupported correction.

Franchise rate is calculated using the total classified ownership count to maintain consistency with the ownership breakdown.

---

## ⚠️ Analytical Limitations

- The dataset includes 50 selected fast-food chains and does not represent the entire U.S. fast-food market.
- The analysis reflects historical business performance in 2021 rather than current market conditions.
- Revenue and store counts alone do not establish profitability.
- Reported chain-level AUV may differ from calculated aggregate sales per store.
- Store expansion and contraction do not explain the underlying business drivers.
- The analysis is descriptive and does not establish causal relationships.

Additional data on operating costs, profitability, customer demand, and geographic performance would support deeper operational analysis.

---

## 🛠️ Tools & Technologies

| Tool | Application |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| DAX | KPI measures and analytical calculations |
| Microsoft Excel | Dataset preparation and validation |

## 🧩 Skills Demonstrated

- Power BI Dashboard Development
- DAX Measures & KPI Design
- Data Preparation & Validation
- Revenue Concentration Analysis
- Operational Performance Benchmarking
- Franchise Ownership Analysis
- Business Growth Analysis
- Data Quality Assessment
- Business Insight Generation
- Data Storytelling

---

## 📚 Data Source

[Top 50 Fast-Food Chains in USA — Kaggle](https://www.kaggle.com/datasets/iamsouravbanerjee/top-50-fastfood-chains-in-usa)

The supplied workbook credits Kaggle as its dataset source.

---

## 📂 Project Files

| File | Description |
|---|---|
| [Power BI File](Fast_Food_Chains_Analysis.pbix) | Interactive Power BI dashboard |
| [Dashboard Report](Fast_Food_Chains_Analysis.pdf) | Complete dashboard exported as PDF |
| [Business Insights](insights.md) | Detailed findings and recommendations |
| [Dashboard Page 1](01_sales_store_performance.png) | Sales and store performance |
| [Dashboard Page 2](02_franchise_growth_strategy.png) | Franchise and growth strategy |

---

**Author:** Nguyen Bich Tra
