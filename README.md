## UAE Public Procurement: Automated Tender &amp; Financial Bid Evaluation Model 

![Automated Technical &amp; Financial Tender Evaluation Dashboard](tender\_dashboard\_preview.png)



![Executive Summary Preview](executive\_summary.png) 

## Executive Business Context 
In major UAE public sector entities (such as RTA, DP World, Abu Dhabi Ports, and Federal Ministries), contract tenders worth millions of Dirhams are awarded using strict **Combined Technical &amp; Financial Evaluation Frameworks**. 

Evaluating tenders solely on the lowest price introduces severe operational risk, including **predatory bidding** (where suppliers bid below actual cost to win, intending to claim variation orders later or default on delivery). 

This project establishes an audit-ready, 3-tab Excel model enforcing a **50% Technical / 50% Financial weighted evaluation** with an **Automated Cost Viability &amp; Predatory Pricing Audit** that flags bids submitted **20% or more below baseline cost estimates**. 

---

## Key Evaluation Results (Tender Ref: UAE-LOG-TENDER-2024-089) 
* **Approved Engineering Baseline:** AED 5,000,000
* **Evaluated Commercial Bids:** 5 UAE Logistics &amp; Freight Vendors
* **Evaluation Weightings:** 50% Technical Score | 50% Financial Score

| Vendor / Bidder Name | Technical Score (100) | Base Bid Offer (AED) | Variance vs Baseline | Financial Score (100) | Combined Score (100) | Final Rank | Cost Viability Status | 

| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- | 

* | **DP World Commercial Logistics** | **98.0** | **AED 4,950,000** | **-1.00%** | **95.5** | **96.75** | **#1 (Winner)** | **VIABLE & APPROVED** | 
* | **Al Futtaim Supply Logistics** | **92.0** | **AED 4,850,000** | **-3.00%** | **91.5** | **91.75** | **#2** | **VIABLE & APPROVED** | 
* | **Emirates Cargo & Warehousing** | **83.0** | **AED 5,100,000** | **+2.00%** | **95.2** | **89.10** | **#3** | **VIABLE & APPROVED** | 
* | **Apex Global Logistics UAE**| **87.0** | **AED 4,750,000** | **-5.00%** | **89.5** | **88.25** | **#4** | **VIABLE & APPROVED**| 
* | **Gulf Pioneer Freight Co** | **67.0** | **AED 3,600,000** | **-28.00%** | **40.0**| **53.50** | **#5** | **PREDATORY / NON-VIABLE** | 

---

## Model Architecture &amp; Key Formulas 

![Financial Audit Preview](financial\_audit.png) 

The workbook is structured into **3 interconnected tabs**: 
1. **Executive Bid Summary**: Aggregates final weighted scores, ranks suppliers dynamically using \`=RANK()\`, and pulls viability flags.
2. **Technical Evaluation**: Scores vendors across 5 weighted criteria (**Equipment Capacity 25%, Past SLA Performance 25%, Technical Compliance 20%, HSE Protocols 15%, Financial Stability 15%**).
3. **Financial &amp; Viability Audit**: Audits bid offers against baseline costs using automated risk rules.
  
## Core Governance Logic:
* **Percentage Variance Formula:**

```
=(B5 - 'Executive Bid Summary'!$B$7) / 'Executive Bid Summary'!$B$7

```

*Calculates percentage deviation of vendor bid* *B5* *against locked baseline cell* *$B$7* *.*

* **Automated Cost Realism &amp; Predatory Pricing Penaliser:**

```
=IF(C5< -0.20, 15, IF(C5< 0, 48 + C5*50, 50 - C5*40))

```

*If a bidder offers &gt;20% below baseline, their score drops automatically to 15/50, penalising non-viable bids.*

* **Dynamic Viability Flag:**

```
=IF(C5< -0.20, "PREDATORY / NON-VIABLE", "VIABLE & APPROVED")

```

*Outputs visual callouts to alert the Tender Committee.*

---

## Tech Stack &amp; Skills Demonstrated

* **Spreadsheet Engineering:** Advanced Excel (Nested IFs, Locked Absolute References `$`, Dynamic RANK, SUM, Cross-Sheet Linking).
* **Commercial Governance:** Public Sector Procurement, Technical &amp; Financial Scoring Models, Predatory Pricing Audits.
* **Domain:** UAE Logistics &amp; Fleet Procurement Contracts.

---

## How to Replicate

1. Download `Automated_Tender_Evaluation_Model.xlsx` from this repository.
2. Open in Microsoft Excel or Google Sheets.
3. Edit cell `B7` on the `Executive Bid Summary` tab to test different baseline cost estimates.
4. Modify vendor bid values in Column `B` of `Financial & Viability Audit` to observe automatic score recalculated and viability re-flagging.
