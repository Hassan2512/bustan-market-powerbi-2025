# Bustan Market — 2025 Annual Review (Power BI)

An interactive **Power BI Project (`.pbip`)** analyzing Bustan Market's 2025 retail performance across 7 branches in Egypt, covering executive sales KPIs, product & customer segmentation, and monthly/branch target achievement.

---

## Key Figures (2025)

| Metric | Value |
|---|---|
| **Total Sales** | **388,107 EGP** |
| **Total Orders** | **1,086** |
| **Active Customers** | **112** |
| **Average Order Value (AOV)** | **357.37 EGP** |
| **2025 Sales Target** | **426,000 EGP** |
| **Target Variance** | **-37,893 EGP** |
| **Overall Achievement** | **91.10%** |

---

## Dashboard Pages

### 1. Executive Overview
- Tracks core KPIs (**Total Sales**, **Total Orders**, **Active Customers**, **Avg Order Value**) with cross-page **Region** and **Quarter** slicers.
- **Monthly Trend:** Sales peaked in **March (56.7K EGP, Ramadan)** and dipped in **October (23.4K EGP)**.
- **Day-of-Week:** **Thursday** led total sales (**65K EGP**), while **Saturday** led order volume (**177 orders**).
- **Regional & Branch Split:** **Greater Cairo** generated **51.44%** of revenue (**199.7K EGP**); **Nasr City** was the top branch (**84,354 EGP / 21.73%**), and the top 3 branches (**Nasr City, Maadi, Smouha**) delivered **60.4%** of total sales.

![Executive Overview](assets/01_overview.jpg)

---

### 2. Products & Customers
- **Customer Loyalty:** **28 Gold Members** (25% of customers) generated **49.50%** of total revenue.
- **Order Size:** **Large Orders (≥ 1,000 EGP)** contributed **109,440 EGP** (**28.20%** of total sales), driven **59.8%** by **Household** (while **Dairy** had zero large orders).
- **Category & Product Mix:** **Household** led revenue (**126.7K EGP**), whereas **Dairy** led unit volume (**1,867 units**). The top 3 products (**Laundry Powder 2kg, Dates 1kg, Instant Coffee**) accounted for **57.7%** of revenue.

![Products & Customers](assets/02_products_customers.jpg)

---

### 3. Targets & Achievement Scorecard
- **Annual Performance:** Actual sales of **388,107 EGP** vs. a target of **426,000 EGP** (**91.10%** attainment, **-37,893 EGP** variance).
- **Monthly & Quarterly:** **Q1** led total revenue (**118.2K EGP**), while **Q3** led target attainment (**91.7%**). **March** had the largest shortfall (**-5,755 EGP**), and **June** recorded the lowest achievement (**90.04%**).
- **Branch Scorecard:** **Aswan Corniche** came closest to target (**92.80%**), with all 7 branches finishing below 100%.

![Targets Scorecard](assets/03_targets.jpg)

---

## Data Model & Technical Highlights

- **Format:** Power BI Project (`.pbip`) using **TMDL** (`project_training.SemanticModel`) and **PBIR** (`project_training.Report`) for Git-friendly version control.
- **Data Cleaning (Power Query / M):**
  - Converted `Sales.OrderDate` from Excel serial integers to `date`.
  - Rewrote the `Targets` query to unpivot all 12 months (Jan–Dec), clean branch names, and build a `TargetDate` key linked to the `Calendar` dimension.
- **Star Schema & DAX (`_Measures`):**
  - 6 relationships connecting `Sales` and `Targets` to `Calendar`, `Products`, `Branches`, and `Customers`.
  - 18 formatted DAX measures covering Sales, Orders, Units, AOV, Gold Member share, Large Order metrics, Target Variance, Achievement %, and conditional formatting.
- **Design:** Custom cohesive theme (`#5D866C`, `#C2A68C`, `#E6D8C3`, `#F5F5F0`) with synced slicers and page navigation across all 3 pages.

---

## Repository Structure

```text
.
├── project_training.pbip              # Power BI Project entry file
├── project_training.Report/           # PBIR report definition, pages, visuals & theme
├── project_training.SemanticModel/    # TMDL semantic model, relationships & DAX measures
├── store_model.xlsx                   # Core retail dataset (Sales, Products, Branches, Customers)
├── messy_sales_Q1.xlsx                # Monthly branch targets source
└── assets/                            # Dashboard screenshots
```

---

## How to Open Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/Hassan2512/bustan-market-powerbi-2025.git
   ```
2. Open `project_training.pbip` in **Power BI Desktop**.
3. Click **Home → Refresh** to load data from the local Excel sources (update file paths in Power Query if moved).
