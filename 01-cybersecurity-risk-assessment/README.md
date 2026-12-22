[← Back to Portfolio Overview](../README.md)

# Project 01: Cybersecurity Risk Assessment for an Oil Refinery — NorthStar Energy

**Author:** Sabre Yousuf | GRC Portfolio Project  
**Assessment Date:** December 2026 (Simulated Baseline)  
**Frameworks Referenced:** NIST CSF 2.0 • NIST SP 800-30 Rev. 1 • NIST SP 800-82 Rev. 3 • IEC 62443 • CIS Controls v8.1

> **Portfolio Disclosure:** This is a **100% fictional, AI-assisted portfolio project** created strictly for Governance, Risk, and Compliance (GRC) demonstration purposes. *NorthStar Energy* (500 employees) and all assets, risk scores, control gaps, timelines, and findings are simulated; no real refinery or confidential organizational data was used. All post-mitigation residual risk scores and reduction percentages are **projected** estimates, not achieved real-world outcomes.

---

## Dashboard Preview

![NorthStar Energy Executive Cybersecurity Risk Dashboard](./screenshots/executive-dashboard.png)

---

## Project Objectives

1. **Demonstrate End-to-End GRC Risk Management:** Execute a structured IT and Operational Technology (OT/SCADA) cybersecurity risk assessment for a mid-sized U.S. oil refinery operating 24/7.
2. **Distinguish Three Risk Tiers Clearly:** Model **Inherent Risk** (before controls), **Current Risk** (with existing controls as of December 2026), and **Projected Residual Risk** (estimated post-remediation state) without conflating baseline and projected figures.
3. **Align to Authoritative Standards & Audit Readiness:** Map all 20 risks to verified **NIST CSF 2.0 subcategories** and define concrete **Audit Evidence Requirements** showing how each control is independently verified before risk closure.
4. **Deliver Executive & Technical Artifacts:** Provide a 6-tab live-formula Excel risk workbook with dynamic 5×5 heat maps and charts, plus a 5-page executive report (PDF and editable Word).

---

## Assessment Methodology

- **Three-Tier Scoring Model (`Inherent ≥ Current ≥ Projected Residual`):**
  - **Inherent Risk:** Raw risk exposure assuming zero security controls exist (`Inherent Likelihood × Inherent Impact`).
  - **Current Risk:** Simulated December 2026 exposure reflecting existing controls—including four foundational quick-wins completed in Nov–Dec 2026 (`ACT-02`, `ACT-03`, `ACT-14`, `ACT-17`).
  - **Projected Residual Risk:** Estimated future exposure **projected** after all 16 outstanding 2027 corrective actions are implemented and validated with independent audit evidence.
- **Quantitative Scale & Thresholds:** `Risk Score = Likelihood (1–5) × Impact (1–5)` (Range: `1–25`) → **Low** (`1–6`), **Medium** (`8–12`), **High** (`15–25`).
- **Asset Scoping:** 14 fictional assets (`AST-01`–`AST-14`) across 7 core categories: Employee Computers, Company Servers, Email Systems, Refinery Control Systems (SCADA/DCS/PLC/SIS), Security Cameras & Physical Access, Employee Databases (HR/Payroll), and Third-Party Vendor Systems.

---

## Key Simulated Findings

| Metric | Inherent (No Controls) | Current (Dec 2026, Simulated) | Projected Residual (Post-Remediation) |
|---|---:|---:|---:|
| **Total Risks Assessed** | 20 | 20 | 20 |
| **High Risks (Score 15–25)** | **17** (85%) | **8** (40%) | **0** (0% — *100% projected elimination*) |
| **Medium Risks (Score 8–12)** | **3** (15%) | **6** (30%) | **4** (20% — *4 OT-adjacent risks*) |
| **Low Risks (Score 1–6)** | **0** (0%) | **6** (30%) | **16** (80% — *within risk appetite*) |
| **Average Risk Score (1–25)** | **18.05** | **11.80** | **5.10** *(Projected)* |

- **Projected Risk Reduction (Current → Projected Residual):** **56.8%** average score drop (`11.80 → 5.10`) — *projected, not yet achieved*.
- **Total Projected Reduction (Inherent → Projected Residual):** **71.7%** (`18.05 → 5.10`).
- **Remediation Status (100% Date/Status Synchronized):** **4 Completed** (Nov–Dec 2026 quick-wins) and **16 Outstanding** across Q1–Q3 2027 (**7 In Progress**, **4 Open**, **5 Planned**).
- **Top Current High-Risk Themes:** Flat IT-to-OT network routing (`RSK-09`), shared 24/7 vendor VPN access to OT jump hosts (`RSK-11`), ransomware exposure on domain-joined backups (`RSK-01`), unpatched IT/OT systems (`RSK-05`), and unscanned refinery USB ports (`RSK-13`).
- **Residual OT Realism:** Four OT-adjacent risks (`RSK-01`, `RSK-09`, `RSK-11`, `RSK-12`) remain at a Projected Residual Score of **8 (Medium)** because the physical/operational impact of an OT disruption remains Major (`4`) even when likelihood is driven down to Unlikely (`2`).

---

## Recommendations

1. **Immediate (30–60 Days — Critical IT/OT Containment):** Deploy immutable/offline WORM backups (`RSK-01`), eliminate shared 24/7 vendor VPN access via time-bound Privileged Remote Access with MFA (`RSK-11`), and enforce USB port lockdown/kiosk scanning across refinery control zones (`RSK-13`).
2. **Short-Term (60–90 Days — Architecture & Vulnerability Management):** Implement Purdue Model IT/OT DMZ network segmentation (`RSK-09`), formalize IT patching SLAs with passive OT vulnerability monitoring (`RSK-05`), and deploy centralized SIEM/EDR monitoring with 365-day retention.
3. **Medium-Term (90–180 Days — Governance & Resilience):** Operationalize formal third-party vendor security assessments (`RSK-07`), conduct tested IT/OT disaster recovery and air-gapped restore drills, and require independent audit-evidence validation before formally closing any risk item.

---

## Deliverables

| File | Description |
|---|---|
| [`NorthStar Energy - Cybersecurity Risk Assessment.xlsx`](./NorthStar%20Energy%20-%20Cybersecurity%20Risk%20Assessment.xlsx) | 6-tab live-formula Excel workbook (`Company Overview` with Framework References & Glossary, `Asset Inventory`, `Risk Register` with 3-tier scoring + NIST CSF 2.0 + Evidence Requirements, 3-tier dynamic `Risk Heat Map`, synchronized `Remediation Plan`, and formula-driven `Executive Dashboard` with 3 native charts). |
| [`NorthStar Energy - Cybersecurity Risk Assessment Report.pdf`](./NorthStar%20Energy%20-%20Cybersecurity%20Risk%20Assessment%20Report.pdf) | 5-page executive PDF report covering Executive Summary, Methodology, Major Findings, Phased Remediation Roadmap, Conclusion, Framework References, and Cybersecurity Glossary. |
| [`NorthStar Energy - Cybersecurity Risk Assessment Report.docx`](./NorthStar%20Energy%20-%20Cybersecurity%20Risk%20Assessment%20Report.docx) | Editable Microsoft Word source of the 5-page executive report. |

---

## Framework References

- **NIST SP 800-30 Rev. 1:** Guide for Conducting Risk Assessments (likelihood/impact scoring and risk tiering).
- **NIST CSF 2.0 (CSWP 29, Feb 2024):** Subcategory control mappings across all six functions.
- **NIST SP 800-82 Rev. 3 & IEC 62443:** Operational Technology (OT/ICS) Purdue Model segmentation, DMZ architecture, and safe containment.
- **CIS Controls v8.1:** Prioritized technical safeguards for MFA, patching, immutable backups, and access monitoring.

---

## Limitations & Assumptions

1. **100% Fictional, AI-Assisted Scope:** NorthStar Energy, its 500-employee headcount, asset inventory, control gaps, and dates are simulated for portfolio demonstration; no real-world refinery data was accessed or referenced.
2. **Qualitative Scoring Subjectivity:** The 1–5 Likelihood and Impact scales provide consistent prioritization across IT and OT, but qualitative ordinal ratings do not replace quantitative financial loss modeling (e.g., FAIR / Monte Carlo analysis).
3. **Point-in-Time Snapshot (December 2026):** Risk ratings reflect the simulated posture as of December 2026 and require ongoing monitoring and annual reassessment.
4. **Projected Residual Risk Estimates:** All residual risk scores and the **56.8% projected risk reduction** assume timely, effective execution of all 16 outstanding 2027 actions and must be confirmed through independent audit evidence testing before risk scores are formally lowered.

---

[← Back to Portfolio Overview](../README.md)
