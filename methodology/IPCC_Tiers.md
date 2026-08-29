# Methodological Overview: Tier 1 Manure Management calculations

## 🧮 Mathematical Equation Framework
This project utilizes the **2006 IPCC Guidelines** for the Agriculture, Forestry, and Other Land Use (AFOLU) sector. For methane ($CH_4$) emissions from manure management, the standard equation applied is:

$$Emission_{CH4} = \sum_{(T)} \frac{N_{(T)} \cdot EF_{(T)}}{10^6}$$

Where:
* **$Emission_{CH4}$** = Total methane emissions from manure management ($Gg \cdot CH_4 \cdot yr^{-1}$)
* **$N_{(T)}$** = Annual population of livestock category $T$ (10,000 Dairy Cows)
* **$EF_{(T)}$** = Emission factor for the defined livestock category ($kg \cdot CH_4 \cdot head^{-1} \cdot yr^{-1}$)

---

## 🌎 Parameter Selection (Vietnam Replication)
To ensure database replication accuracy between FAO EX-ACT and the IPCC framework, the following standard boundaries are configured:
* **Climate Zone Assignment:** Warm Tropical Region parameters.
* **Emission Factor (EF):** Default values applied dynamically via the automated Tier 1 lookup engine.
* **Manure Management System (MMS) Index:** Allocation ratios will contrast lagoon, liquid slurry, and pasture splits across tracking databases.
