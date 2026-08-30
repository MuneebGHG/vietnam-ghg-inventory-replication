# Replicating Vietnam AFOLU Carbon Accounting: EX-ACT vs. IPCC Inventory Software

## 🎯 Project Objective
This portfolio project establishes a rigorous data-replication pipeline, migrating a specific Agriculture, Forestry, and Other Land Use (AFOLU) carbon project natively built in the FAO's **EX-ACT tool** directly into the official **2006 IPCC Inventory Software**. The primary goal is to conduct an independent verification of national-level methane ($CH_4$) and nitrous oxide ($N_2O$) baseline variances against dynamic project-level carbon balance models for **Vietnam**.

---

## 📊 Inventory & Accounting Boundaries
* **Geographical Scope:** Vietnam (National / Specific Eco-Zone parameters)
* **Inventory Baseline Year:** 2026
* **Sector Classification:** Sector 3 - Agriculture, Forestry, and Other Land Use (AFOLU)
* **Target Category:** 3.A.2 Manure Management (Subcategory: 3.A.2.a.i - Dairy Cows)
* **GWP Metric Applied:** IPCC Fifth Assessment Report (AR5) - 100-year time horizon

---

## 🛠️ Methodological Framework & Tiers
To robustly test the sensitivity of the accounting databases, this project contrasts two discrete computational approaches:
1. **IPCC Software Pipeline:** Implemented **Tier 1 Methodology** leveraging normalized regional default emission factors synced to a static 10,000 dairy cow herd population (500 kg TAM).
2. **EX-ACT Baseline:** Evaluated against localized dynamic land-use and herd-management changes over time.

---

## 📈 Key Analytical Insights & Variance Analysis
*(The Tier 1 analytical simulation executed inside the IPCC database environment successfully computed a total methane footprint of **5 Gg $CH_4$** for the 2026 baseline herd configuration (10,000 head). Applying the GWP AR5 time-horizon parameter, this converts to **140 Gg $CO_2$ Equivalents** of direct manure emissions.

### 📊 Calculated Emissions Time-Series Output:
![Vietnam 2026 Methane Chart](data/vietnam_2026_emissions.png)
.)*

---

## 💼 Core Competencies Demonstrated
* **Standards Alignment:** 2006 IPCC Guidelines for National Greenhouse Gas Inventories
* **Tools Utilization:** IPCC Inventory Software (v2.8+), FAO EX-ACT (Environmental Services)
* **Core Skills:** Scope 1 Direct Emissions Modeling, Activity Data Quality Assurance, Database Integrity Verification
