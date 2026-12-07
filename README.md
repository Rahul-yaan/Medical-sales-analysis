<div align="center">

# 💊 Medicine Sales Analysis

### An interactive Power BI dashboard built on 15,437 medicine sales from 2022–2023

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-Measures-8A2BE2?style=for-the-badge)
![Data](https://img.shields.io/badge/Data-5%20CSV%20tables-C2187A?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-2EA043?style=for-the-badge)

**[🔴 Live dashboard](https://project.novypro.com/KnF4wU)** &nbsp;·&nbsp;
**[📄 PDF report](Drug%20Sales%20Analysis%20Dashboard.pdf)** &nbsp;·&nbsp;
**[🎞 Presentation](Medicine%20Sales%20Analysis%20%E2%80%94%20Project%20Presentation.pdf)** &nbsp;·&nbsp;
**[💼 LinkedIn](https://www.linkedin.com/in/saddam-ansari-dataanalyst/)** &nbsp;·&nbsp;
**[🗂 Portfolio](https://www.novypro.com/profile_projects/saddamansari)**

<img src="https://github.com/user-saddam123/Medicine-Sales-Analysis/assets/123800896/da7d57ff-84c2-418a-b797-bbd2a9aacc1b" alt="Overview page of the Drug Sales dashboard" width="900">

</div>

---

## 📌 At a glance

| 💰 Revenue | 📈 Profit | 🎯 Margin | 📦 Units sold | 🧾 Transactions | 👥 Customers |
|:--:|:--:|:--:|:--:|:--:|:--:|
| **$64.7M** | **$53.0M** | **81.9%** | **244,665** | **15,437** | **200** |

<sub>Figures cover sales dated 2022–2023, the same scope as the dashboard. 2023 alone is $61.7M, or 95% of revenue.</sub>

## 📑 Contents

- [Objective](#-objective)
- [Key insights](#-key-insights)
- [Dashboard tour](#-dashboard-tour)
- [Dataset and data model](#-dataset-and-data-model)
- [Data quality notes](#-data-quality-notes)
- [Tools and techniques](#-tools-and-techniques)
- [Repository structure](#-repository-structure)
- [How to explore](#-how-to-explore)
- [About the author](#-about-the-author)

---

## 🎯 Objective

Stakeholders asked for a clear picture of medicine sales performance so they could plan the next year.

The goal was to turn raw sales data into a **three-page Power BI report** that answers one question: **where do revenue and profit come from?** That breaks down into which drugs, which customers, which countries and which months.

---

## 💡 Key insights

| | Insight | The numbers |
|:--:|---|---|
| 💊 | **Five drugs earn almost a quarter of revenue** | Lisinopril ($3.22M), Doxycycline, Ergocalciferol, Clonazepam and Ezetimibe bring in $15.0M, or 23.3% of revenue. |
| 📉 | **High volume doesn't mean high profit** | Hydrochlorothiazide is a top-5 seller by units but keeps only **6.5%** of each sale. Montelukast keeps 8.3%. The average is 81.9%. |
| 👵 | **Customers aged 51+ drive the business** | They bring **52.9%** of revenue, more than every other age group combined. |
| 🏪 | **Resellers buy in bulk** | Sellers make 26% of transactions but bring **87.8%** of revenue: about 53 units per order, against 2.6 for end users. |
| 🌍 | **Two countries bring in two-thirds** | Canada (44.7%) and Australia (21.2%) make up **65.9%**. Revenue tracks customer count, so growth means more customers, not bigger orders. |
| 📅 | **2023 was steady, not seasonal** | Every month landed between $4.2M and $5.8M. July was the peak, February the low, and Q3 the best quarter ($16.1M). |
| ⚠️ | **Nearly half of revenue carries compliance risk** | **45.8%** comes from drugs marked *Non-Compliant* by the EMA (28.5%) or *Pending Review* by Health Canada (17.3%). The compliance table ships with the data but isn't on the dashboard. |

### ✅ Recommendations

1. **Clear the compliance backlog first.** It puts almost half of revenue at risk.
2. **Reprice or drop thin-margin drugs** such as Hydrochlorothiazide and Montelukast.
3. **Grow beyond Canada and Australia** by winning customers in Europe and the US.
4. **Protect the core segments:** resellers and customers aged 51+.
5. **Fix the data** before the next cycle (see [Data quality notes](#-data-quality-notes)).

---

## 📊 Dashboard tour

The report has three pages. A side rail of icon buttons moves between them, and each page has its own filters.

### 1️⃣ Overview: *Which drugs and customers lead or lag?*

<img src="https://github.com/user-saddam123/Medicine-Sales-Analysis/assets/123800896/da7d57ff-84c2-418a-b797-bbd2a9aacc1b" alt="Overview page" width="800">

- **Five KPI cards** for quantity, COGS, revenue, profit and profit margin. Each shows the selected month, the previous month and the % change.
- **Top/Bottom drugs chart** with a slider that picks *N*, and buttons that re-rank by transactions, profit, revenue or units sold.
- **Top/Bottom customers chart** with its own toggle. A callout above each chart gives that group's share of all units sold.

### 2️⃣ Customers: *Who buys, and where?*

<img src="https://github.com/user-saddam123/Medicine-Sales-Analysis/assets/123800896/42c9ddc0-12cf-4ab5-9796-af5591932e0e" alt="Customer insights page" width="800">

- **KPIs:** total customers, average revenue per customer and total revenue.
- **Revenue by country**, shown as a map or a chart through a bookmark toggle.
- **Revenue by gender** (donuts), **by buyer type** (Seller vs User) and **by age group** (columns).

### 3️⃣ Trends: *When do sales happen?*

<img src="https://github.com/user-saddam123/Medicine-Sales-Analysis/assets/123800896/7abd6c3f-3bda-4f56-b814-14b79902ead5" alt="Trend analysis page" width="800">

- **KPIs:** total transactions and total revenue.
- **Revenue by year, quarter and month** as area and line charts.
- **Month-over-month % change** as positive and negative bars.
- **Weekday heatmap** of revenue for the top five drugs, coloured from lowest to highest.

> 👉 For the full interactive experience, open the **[live dashboard](https://project.novypro.com/KnF4wU)**.

---

## 📦 Dataset and data model

Five CSV files in [`Drug Dashboard Resources/`](Drug%20Dashboard%20Resources) form a star schema. The sales table is the fact table.

| File | Rows | What it holds |
|---|--:|---|
| `FactTable.csv` | 16,314 | One row per sale: drug, customer, units, date and buyer type |
| `CustomerTable.csv` | 200 | Customer age, gender, country and type (Frequent, New, Preferred) |
| `DrugLookup.csv` | 40 | Drug name, unit price, production cost and compliance ID |
| `RegulatoryCompliance.csv` | 5 | Compliance status and regulator (FDA, EMA, Health Canada, TGA, MHRA) |
| `MonthlyTargets.csv` | 50 | A revenue target for each month from Jan 2022 to Feb 2026 |

```mermaid
erDiagram
    CUSTOMER ||--o{ SALES : buys
    DRUG ||--o{ SALES : "sold in"
    COMPLIANCE ||--o{ DRUG : classifies
    MONTHLY_TARGET ||..o{ SALES : "by month"

    SALES {
        int SaleID PK
        int DrugID FK
        int CustomerID FK
        int UnitsSold
        date SaleDate
        string BuyerType
    }
    CUSTOMER {
        int CustomerID PK
        string FirstName
        string LastName
        int Age
        string Gender
        string Country
        string OtherCustomerInfo
    }
    DRUG {
        int DrugID PK
        int RegulatoryComplianceID FK
        string DrugName
        float UnitSalesPrice
        float CostOfProduction
        string Treats
    }
    COMPLIANCE {
        int RegulatoryComplianceID PK
        string ComplianceStatus
        string RegulatoryBody
        string ComplianceDetails
    }
    MONTHLY_TARGET {
        date Date PK
        float MonthlyTarget
    }
```

### 🧮 Core measures

| Measure | Formula |
|---|---|
| Revenue | `UnitsSold × UnitSalesPrice` |
| COGS | `UnitsSold × CostOfProduction` |
| Profit | `Revenue − COGS` |
| Profit margin | `Profit ÷ Revenue` |
| MoM change | `(This month − Last month) ÷ Last month` |

<details>
<summary><b>📋 Column reference for every table</b> (click to expand)</summary>

#### FactTable (sales)
| Column | Type | Description |
|---|---|---|
| SaleID | Integer | Unique ID for each sale |
| DrugID | Integer | Drug sold (links to DrugLookup) |
| CustomerID | Integer | Customer who bought it (links to CustomerTable) |
| UnitsSold | Integer | Units sold in the transaction |
| SaleDate | Date | Date of the sale |
| BuyerType | String | `Seller` (reseller) or `User` (end user) |

#### CustomerTable
| Column | Type | Description |
|---|---|---|
| CustomerID | Integer | Unique ID for each customer |
| FirstName | String | First name |
| LastName | String | Last name |
| Age | Integer | Age in years |
| Gender | String | Male, Female or Other |
| Country | String | Australia, Canada, France, Germany, United Kingdom or United States |
| OtherCustomerInfo | String | Frequent Buyer, New Customer or Preferred Customer |

#### DrugLookup
| Column | Type | Description |
|---|---|---|
| DrugID | Integer | Unique ID for each drug |
| RegulatoryComplianceID | Integer | Compliance category (links to RegulatoryCompliance) |
| DrugName | String | Name of the drug |
| UnitSalesPrice | Float | Sale price per unit |
| CostOfProduction | Float | Production cost per unit |
| Treats | String | What the drug treats |

#### RegulatoryCompliance
| Column | Type | Description |
|---|---|---|
| RegulatoryComplianceID | Integer | Unique ID for each category |
| ComplianceStatus | String | Compliant, Non-Compliant, Pending Review, Compliant with Conditions or Not Applicable |
| RegulatoryBody | String | FDA, EMA, Health Canada, TGA or MHRA |
| ComplianceDetails | String | Short note on the status |

#### MonthlyTargets
| Column | Type | Description |
|---|---|---|
| Date | Date | First day of the month |
| MonthlyTarget | Float | Revenue target for that month |

</details>

---

## 🧪 Data quality notes

Checks on the raw CSVs turned up a few things to keep in mind:

- 🎯 **Targets are actual sales plus 10%.** Every month lands at exactly 90.9% of target, so the targets can't be used to judge performance.
- 👥 **Customer names repeat.** 198 of 200 customers share a full name with someone else. Rank customers by `CustomerID`, not by name.
- 💊 **Lisinopril appears twice** (IDs 8 and 21) at different prices ($431.44 and $182.87).
- 📆 **2022 holds one sale per day** (365 in all), so the jump from $3.0M in 2022 to $61.7M in 2023 reflects a gap in the data, not real growth.
- 🗓 **877 sales are dated 2024 to Feb 2026.** They fall outside the dashboard's 2022–2023 scope.

---

## 🧰 Tools and techniques

| Tool | Used for |
|---|---|
| **Power BI Desktop** | Data model, report design and interactivity |
| **DAX** | Revenue, COGS, profit, margin, month-over-month and Top N measures |
| **Bookmarks and buttons** | Top/Bottom toggles, metric switcher, map/chart toggle and page navigation |
| **Numeric parameter (slider)** | Picking how many drugs or customers to show |
| **Conditional formatting** | Weekday heatmap and coloured up and down variance arrows |
| **Novypro** | Publishing the live, shareable dashboard |

---

## 📁 Repository structure

```
📦 Medicine-Sales-Analysis
 ┣ 📂 Drug Dashboard Resources
 ┃ ┣ 📄 CustomerTable.csv
 ┃ ┣ 📄 DrugLookup.csv
 ┃ ┣ 📄 FactTable.csv
 ┃ ┣ 📄 MonthlyTargets.csv
 ┃ ┗ 📄 RegulatoryCompliance.csv
 ┣ 📄 Drug Sales Analysis Dashboard.pdf
 ┣ 📄 Medicine Sales Analysis — Project Presentation.pdf
 ┗ 📄 README.md
```

---

## 🚀 How to explore

1. **Click around the live report** on [Novypro](https://project.novypro.com/KnF4wU). This is the best way to see the filters and toggles.
2. **Skim the static version** in [`Drug Sales Analysis Dashboard.pdf`](Drug%20Sales%20Analysis%20Dashboard.pdf), or read the findings as a 15-slide [presentation](Medicine%20Sales%20Analysis%20%E2%80%94%20Project%20Presentation.pdf).
3. **Rebuild it yourself:** load the five CSVs into Power BI, Excel or Python and use the [core measures](#-core-measures) above.

> ℹ️ The `.pbix` file has been removed from this repository. The live link and the PDF show the finished report.

---

## 👋 About the author

**Saddam Ansari**, Data Analyst · 📍 India

I've built **65+ Power BI projects**, all in my [Novypro portfolio](https://www.novypro.com/profile_projects/saddamansari). This one took 7–10 days, from data model to final design.

🤝 **Open to internships, entry-level data roles and freelance Power BI work.** Let's connect on [LinkedIn](https://www.linkedin.com/in/saddam-ansari-dataanalyst/).

<div align="center">

⭐ **If this project helped or inspired you, please star the repo!** ⭐

</div>
