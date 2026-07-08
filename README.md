<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F0C29,50:302B63,100:24243E&height=200&section=header&text=Business%20Dashboard&fontSize=50&fontColor=D8B4FE&animation=fadeIn&fontAlignY=38&desc=Turning%20Raw%20Business%20Data%20Into%20Boardroom-Ready%20Decisions&descAlignY=58&descSize=16"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=A78BFA&center=true&vCenter=true&width=650&lines=Sales.+Revenue.+Profit.+One+Dashboard.;Built+with+Power+BI+%2B+DAX+%2B+Power+Query;From+Raw+Data+to+Real+Decisions" alt="Typing SVG" />
</a>

<br/>

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Advanced%20Measures-6D28D9?style=for-the-badge&logo=powerbi&logoColor=white)
![Status](https://img.shields.io/badge/Status-Production%20Ready-22C55E?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-4C1D95?style=for-the-badge)

</div>

---

## 🪞 The Problem This Solves

Somewhere, right now, a manager is waiting on a spreadsheet someone else has to email them. By the time it lands, the numbers are already a week old.

This dashboard exists so that question never has to be asked twice. One connected data model, one set of trusted KPIs, and every stakeholder — from a category lead to the CFO — looking at the same live numbers instead of six conflicting versions of "the truth."

---

## ⚡ What Makes This Different

| Typical BI Project | This Project |
|---|---|
| Static charts, no drill-down | Fully interactive cross-filtering across every visual |
| One flat table of numbers | Layered KPIs — sales → margin → growth → regional split |
| Hardcoded metrics | Dynamic DAX measures that recalculate on any filter, any slice |
| Built for a grade | Built like it ships to a real stakeholder on Monday morning |

---

## 🏗️ Architecture

```
                     ┌─────────────────────────┐
                     │   Raw Business Data      │
                     │   (Excel / CSV Sources)  │
                     └────────────┬────────────┘
                                  │
                     ┌────────────▼────────────┐
                     │   Power Query (ETL)      │
                     │   Clean → Shape → Merge  │
                     └────────────┬────────────┘
                                  │
                     ┌────────────▼────────────┐
                     │   Star Schema Data Model │
                     │   Fact + Dimension Tables│
                     └────────────┬────────────┘
                                  │
                     ┌────────────▼────────────┐
                     │   DAX Measure Layer      │
                     │   KPIs · Ratios · Trends │
                     └────────────┬────────────┘
                                  │
                     ┌────────────▼────────────┐
                     │   Power BI Report Layer  │
                     │   Interactive Dashboard  │
                     └─────────────────────────┘
```

---

## 🎯 Core KPIs Delivered

<div align="center">

| KPI | Business Question It Answers |
|---|---|
| 💰 **Total Revenue** | How much are we bringing in, right now, at any filter level? |
| 📊 **Profit Margin %** | Are we actually making money, or just moving volume? |
| 📈 **YoY Growth Rate** | Are we accelerating or plateauing? |
| 🗺️ **Regional Performance** | Where should the next dollar of investment go? |
| 🏷️ **Category Contribution** | Which products are carrying the business? |

</div>

---

## ⚙️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=powerbi&theme=dark"/> &nbsp;
![DAX](https://img.shields.io/badge/DAX-6D28D9?style=flat-square&logo=powerbi&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-8B5CF6?style=flat-square&logo=powerbi&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)

</div>

---

## 🖼️ Dashboard Preview

<div align="center">

*(Drop your exported dashboard screenshot here — this is the single highest-impact addition you can make to this repo)*

```
![Dashboard Preview](assets/dashboard_preview.png)
```

</div>

---

## 📐 Signature DAX Measures

```dax
Total Revenue = SUM(Sales[Sales_Amount])

Profit Margin % =
DIVIDE([Total Profit], [Total Revenue])

Revenue Growth (YoY) =
VAR CurrentPeriod = [Total Revenue]
VAR PriorPeriod =
    CALCULATE([Total Revenue], SAMEPERIODLASTYEAR('Date'[Date]))
RETURN
    DIVIDE(CurrentPeriod - PriorPeriod, PriorPeriod)

Top Performing Region =
TOPN(1, VALUES(Sales[Region]), [Total Revenue], DESC)

Category Contribution % =
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL(Sales[Category])))
```

*(Swap these for your actual measures from the .pbix Data pane — real formulas > templated ones, always.)*

---

## 📂 Repository Structure

```
PowerBI-Business-Dashboard/
├── data/
│   └── business_data.csv
├── PowerBI_Business_Dashboard.pbix
├── assets/
│   └── dashboard_preview.png
├── docs/
│   └── dax_measures.md
└── README.md
```

---

## 🚀 Run It Yourself

```bash
git clone https://github.com/Praveen071909/PowerBI-Business-Dashboard.git
```

1. Install [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop) (free)
2. Open `PowerBI_Business_Dashboard.pbix`
3. Click into any visual — every filter cascades live across the entire report

---

## 🔍 What I'd Build Next

- [ ] Row-level security so regional managers only see their own numbers
- [ ] Power BI Service publishing for real-time team-wide access
- [ ] Native forecasting layer for revenue and margin projection
- [ ] Automated refresh from a live database connection instead of static files

---

## 🧠 Why This Project Matters

Anyone can put numbers on a chart. This project is about the layer underneath the chart — a clean data model, KPIs that actually mean something when you slice them ten different ways, and a report built the way a real BI team would hand it off, not the way a tutorial tells you to.

---

<div align="center">

## 👤 Author

**Praveen D**

[![GitHub](https://img.shields.io/badge/GitHub-1E1B4B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Praveen071909)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-6D28D9?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/praveen-d-707884281)
[![Gmail](https://img.shields.io/badge/Gmail-4C1D95?style=for-the-badge&logo=gmail&logoColor=white)](mailto:praveend@karunya.edu.in)

<br/>

*"Data doesn't drive decisions. Clarity does."*

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:24243E,50:302B63,100:0F0C29&height=120&section=footer"/>

</div>
