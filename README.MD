# Super Store Interactive Dashboard 🛒

A fully interactive, parameter-driven sales analytics dashboard built on the **Sample Superstore dataset** — allowing users to dynamically switch between Sales, Profit, and Quantity metrics across Category, Segment, Ship Mode, Sub-Category, and State — all from a single unified view.

> This is not a static dashboard — every chart responds in real time to user clicks via **Parameter Actions**, **Dynamic Calculated Fields**, and **State Highlighting**.

---

## 🔗 Live Dashboard

[View on Tableau Public](https://public.tableau.com/app/profile/shubham.gupta2025/viz/SuperStoreInteractiveDashboard_17585358556510/Dashboard1)

---

## 📸 Dashboard Preview

![Super Store Interactive Dashboard](tableau/dashboard.png)

---

## ⚙️ How Interactivity Works

| Feature | How to Use | Effect |
|---|---|---|
| **Select A Metric** | Click Sales / Profit / Quantity | All 6 charts redraw instantly |
| **Select A State** | Click any state in the list | Selected state highlights across charts |
| **State Parameter** | Dropdown — default: California | Filters state highlight across all views |
| **KPI Trend Cards** | Always visible at top | Shows Sales, Profit & Quantity trends over time |

---

## 📊 Dashboard Charts

| Chart | Type | Description |
|---|---|---|
| 📈 Sales / Profit / Quantity KPI Cards | KPI + Trend Line | Headline metrics with time-series trend |
| 🗺️ Select A State | Ranked Bar Chart | All US states ranked by selected metric |
| 🛍️ Sub Category X | Horizontal Bar Chart | 17 sub-categories ranked by selected metric |
| 👥 Segment X | Horizontal Bar Chart | Consumer, Corporate, Home Office by metric |
| 📦 Category X | Horizontal Bar Chart | Furniture, Office Supplies, Technology by metric |
| 🚚 Ship Mode X | Horizontal Bar Chart | Standard, Second, First Class, Same Day by metric |

---

## 📌 Snapshot — Key Numbers (Sales View)

| Metric | Value |
|---|---|
| 💰 Total Sales | $457,688 |
| 📈 Total Profit | $76,381 |
| 📦 Total Quantity | 7,667 |
| 🥇 Top Sub-Category | Phones — $67,965 |
| 🥈 Second Sub-Category | Chairs — $63,079 |
| 🏆 Top Category | Technology — $159,271 |
| 🚚 Top Ship Mode | Standard Class — $255,739 |
| 👥 Top Segment | Consumer — $229,636 |
| 📍 Default State | California (highlighted) |

---

## 🧠 Technical Highlights

### Parameter 1 — Dynamic Metric Switcher
```
CASE [Parameter 1]
  WHEN "Profit"   THEN [Profit]
  WHEN "Sales"    THEN [Sales]
  WHEN "Quantity" THEN [Quantity]
END
```
One calculated field powers all 6 charts simultaneously.

### State Parameter — State Highlighting
```
IF [State] = [State Parameter] THEN "select"
ELSE [Parameter 1]
END
```
Highlights the selected state in a distinct color without filtering out other states.

### Parameter Actions
Click-based triggers that update parameter values in real time — no dropdowns, no filter dialogs. Clicking a metric or a state **instantly redraws the entire dashboard**.

---

## 📁 Project Structure

```
SUPER_STORE_INTERACTIVE_DASHBOARD/
├── data/
│   └── Sample - Superstore.xls         # Source dataset
├── tableau/
│   └── Super Store Interactive Dashboard.twbx  # Tableau workbook
│   └── dashboard.png                   # Dashboard preview
│               
├── README.md                           # Project overview (this file)
└── analysis_report.md                  # Detailed insights & recommendations
```

---

## 🗃️ Dataset Details

| Field | Description |
|---|---|
| `Order Date` | Transaction date |
| `Category` | Furniture, Office Supplies, Technology |
| `Sub-Category` | 17 sub-categories |
| `Segment` | Consumer, Corporate, Home Office |
| `Ship Mode` | Standard Class, Second Class, First Class, Same Day |
| `State` | US state of the customer |
| `Sales` | Revenue per transaction |
| `Profit` | Profit per transaction |
| `Quantity` | Units ordered |

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| <img src="https://img.icons8.com/?size=20&id=9Kvi1p1F0tUo&format=png&color=000000"/> **Tableau Desktop 2025.2** | Dashboard building, parameters & calculated fields |
| **Tableau Public** | Publishing & sharing |
| **Microsoft Excel (.xls)** | Source data format |
| **VS Code** | Project management & GitHub workflow |
| **Git & GitHub** | Version control |

---

## 💡 Key Takeaways

- ⚙️ **Fully dynamic dashboard** — one metric selector switches all 6 charts simultaneously using Parameter Actions
- 📍 **State highlighting** — click any state to benchmark it against all others without losing context
- 📱 **Phones ($67,965) and Chairs ($63,079)** are the top sub-categories by Sales
- 🛒 **Consumer segment dominates** with $229,636 — nearly 2x Corporate at $147,175
- 🚚 **Standard Class** is the preferred shipping method at $255,739 — 2.7x the next tier
- 🏪 **Technology leads** all categories at $159,271, closely followed by Furniture at $156,065

> For detailed chart-level insights, parameter explanations, and calculated field formulas, see [analysis_report.md](analysis_report.md)

---

## 👤 Contact

**Shubham Gupta**

[![Tableau](https://img.icons8.com/?size=20&id=9Kvi1p1F0tUo&format=png&color=000000) Tableau Public](https://public.tableau.com/app/profile/shubham.gupta2025) &nbsp;|&nbsp;
[LinkedIn](https://www.linkedin.com/in/theshubhamguptaa/) &nbsp;|&nbsp;
[gshubham7557@gmail.com](mailto:gshubham7557@gmail.com)