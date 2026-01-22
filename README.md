# Solar Portfolio Performance Dashboard (Power BI)

## Overview
This project presents an executive Power BI dashboard analysing Q2 2025 performance across a multi-site solar portfolio.  
The focus is on **generation, availability, performance ratio (PR), revenue**, and **data quality transparency**.

The dashboard is designed for monthly executive review.

---

## Dataset
- 5 solar sites
- Daily data for Q2 2025 (April–June)
- 455 rows (100% row retention)

---

## Key Features
- Executive KPI cards: Actual vs Budget with variance
- Site and month slicers
- Daily generation trend vs budget
- Site-level comparison table with conditional formatting
- Availability and PR trend analysis
- Dedicated **Data Quality Audit** page

---

## Data Quality Approach
Rather than removing problematic rows, unreliable measurements were marked as **NULL** while preserving valid data such as generation and revenue.

### Identified Issues
- Availability scaling error (Site G)
- Contradictory availability vs generation (Site N, April)
- Revenue decimal error (Site P, June)
- Physically impossible irradiation values (Site P, April 1–16)

All corrections are documented and reproducible.

---

## Tools & Techniques
- Power BI Desktop
- Power Query (systematic data profiling and transformations)
- DAX (NULL-safe aggregations, weighted averages, variance measures)
- Star-schema modelling with Calendar dimension

---

## Notes
The `.pbix` file is provided for completeness.  
For review purposes, the **PDF and screenshots** are recommended.

---

## Author
Alper Kocer
