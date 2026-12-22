[← Back to Portfolio Overview](../README.md)

# Project 02: NIST CSF 2.0 Compliance Gap Analysis — NorthStar Energy

**Author:** Sabre Yousuf | GRC Portfolio Project  
**Assessment Date:** December 2026 (Simulated Baseline)  
**Frameworks Referenced:** NIST CSF 2.0 (CSWP 29, Feb 2024) • NIST SP 800-53 Rev. 5 • NIST SP 800-82 Rev. 3 • IEC 62443 • CIS Controls v8.1 • TSA Security Directives

> **Portfolio Disclosure:** This is a **100% fictional, AI-assisted portfolio project** created strictly for Governance, Risk, and Compliance (GRC) demonstration purposes. *NorthStar Energy* (500 employees, U.S. oil refinery) and all baseline maturity scores, control gaps, timelines, and findings are simulated; no real refinery or confidential organizational data was used. All December 2026 baseline ratings are **simulated**, and all post-remediation target maturity scores and improvement percentages are **projected** estimates—not achieved real-world outcomes.

---

## Dashboard Preview

![NorthStar Energy NIST CSF 2.0 Compliance and Maturity Dashboard](./screenshots/compliance-dashboard.png)

---

## Project Objectives

1. **Benchmark Compliance Against NIST CSF 2.0:** Evaluate 30 authentic NIST CSF 2.0 subcategories (5 per function across **Govern, Identify, Protect, Detect, Respond, and Recover**) for a mid-sized U.S. oil refinery operating converged IT and OT/SCADA networks.
2. **Quantify Maturity Gaps Honestly:** Apply a 0–5 maturity scoring model (`0 = Non-Existent` to `5 = Optimized`) that clearly separates the **simulated December 2026 baseline** from **projected post-remediation target maturity**.
3. **Establish End-to-End GRC Traceability:** Link every control gap directly to Project 01's Risk Register (`RSK-01`–`RSK-20`), Asset Inventory (`AST-01`–`AST-14`), and consistent Responsible Owners, while defining concrete **Audit Evidence Requirements** to prevent "paper compliance."
4. **Deliver Executive & Technical Artifacts:** Produce a 5-tab live-formula Excel compliance workbook with native charts and a strictly 5-page executive gap analysis report (Word & PDF).

---

## Assessment Methodology

- **NIST CSF 2.0 Six-Function Architecture:** Covers 30 verified subcategories—5 each across **Govern (GV)**, **Identify (ID)**, **Protect (PR)**, **Detect (DE)**, **Respond (RS)**, and **Recover (RC)**.
- **Maturity Scale (0–5) & Compliance Thresholds:**
  - `Maturity Gap = Projected Target Maturity − Simulated Current Maturity` (always `>= 0`).
  - **Compliant:** `Gap = 0` (`Current >= Target`, verified with audit evidence).
  - **Partially Compliant:** `Gap = 1` (foundational control exists, needs full IT/OT coverage or testing).
  - **Non-Compliant:** `Gap >= 2` (material control deficiency requiring prioritized remediation).
- **Risk Prioritization & Phased Execution:** Gaps are categorized as **High**, **Medium**, or **Low** risk and sequenced across five phases: Completed Baseline (Nov–Dec 2026), 30-Day Quick Wins, 60-Day Core Controls, 90-Day OT/IT Hardening, and 180-Day Maturity & Continuous Monitoring.

---

## Key Simulated Findings & Projected Maturity Improvements

| NIST CSF 2.0 Function | Subcategories Assessed | Current Avg Maturity (Simulated) | Target Avg Maturity (Projected) | Projected Maturity Gain | % Projected Improvement | Compliant / Partial / Non-Compliant | High / Med / Low Risk |
|---|---:|---:|---:|---:|---:|:---:|:---:|
| **Govern (GV)** | 5 | 2.00 | 3.60 | +1.60 | +80.0% | 1 / 1 / 3 | 1 / 3 / 1 |
| **Identify (ID)** | 5 | 1.80 | 3.40 | +1.60 | +88.9% | 0 / 3 / 2 | 1 / 3 / 1 |
| **Protect (PR)** | 5 | 2.60 | 4.00 | +1.40 | +53.8% | 2 / 0 / 3 | 3 / 0 / 2 |
| **Detect (DE)** | 5 | 1.60 | 3.40 | +1.80 | +112.5% | 0 / 3 / 2 | 2 / 2 / 1 |
| **Respond (RS)** | 5 | 1.80 | 3.40 | +1.60 | +88.9% | 1 / 2 / 2 | 2 / 2 / 1 |
| **Recover (RC)** | 5 | 1.80 | 3.40 | +1.60 | +88.9% | 0 / 3 / 2 | 2 / 1 / 2 |
| **TOTAL / PORTFOLIO AVG** | **30** | **1.93** | **3.53** | **+1.60** | **+82.8%** *(Projected)* | **4 / 12 / 14** | **11 / 11 / 8** |

- **Remediation Status (100% Date/Status Synchronized):** **4 Completed** baseline controls (Nov–Dec 2026: `GV.RM-01`, `PR.AA-03`, `PR.AT-01`, `RS.CO-02`) and **26 Outstanding** 2027 actions (**12 In Progress**, **6 Open**, **8 Planned**).
- **Greatest Baseline Deficit:** **Detect (1.60 Simulated)** — lack of centralized SIEM with 365-day retention (`DE.CM-09`) and OT protocol-aware network monitoring (`DE.CM-01`) drives the largest projected improvement (`+1.80`, `+112.5%`).
- **Top High-Risk Gaps (11 Total):** Supply chain TPRM integration (`GV.SC-03`), automated IT/passive OT vulnerability management (`ID.RA-01`), least-privilege RBAC/UAR (`PR.AA-05`), encryption & WORM backups (`PR.DS-01`), Purdue Model IT/OT segmentation & vendor PRA (`PR.IR-01`), OT DPI/IDS (`DE.CM-01`), SIEM/EDR (`DE.CM-09`), integrated IT/OT IRP (`RS.MA-01`), DMZ containment (`RS.MI-01`), formal DRP (`RC.RP-01`), and verified air-gapped restore drills (`RC.RP-03`).

---

## Recommendations

1. **Prioritize Detect & Protect High-Risk Gaps (30–90 Days):** Deploy centralized SIEM/EDR with 365-day log retention (`DE.CM-09`), passive OT protocol-aware IDS (`DE.CM-01`), Purdue Model IT/OT DMZ segmentation (`PR.IR-01`), least-privilege RBAC/UAR (`PR.AA-05`), and immutable WORM backups (`PR.DS-01`).
2. **Formalize Governance, Supply Chain & Vulnerability Management (60–120 Days):** Integrate third-party vendor security reviews into procurement (`GV.SC-03`) and operationalize automated IT patching SLAs paired with passive OT vulnerability scanning (`ID.RA-01`).
3. **Validate Respond & Recover Readiness (90–180 Days):** Execute joint IT/OT incident response tabletop exercises (`RS.MA-01`), DMZ containment drills (`RS.MI-01`), and verified air-gapped backup restoration tests (`RC.RP-03`), requiring independent audit artifacts before closing any subcategory gap.

---

## Deliverables

| File | Description |
|---|---|
| [`NorthStar Energy - NIST CSF 2.0 Compliance Gap Analysis.xlsx`](./NorthStar%20Energy%20-%20NIST%20CSF%202.0%20Compliance%20Gap%20Analysis.xlsx) | 5-tab live-formula Excel workbook (`Overview & Methodology`, `NIST CSF 2.0 Gap Assessment`, `Function Summary`, `Remediation Roadmap`, and `Compliance Dashboard` with 3 native charts and 0 formula errors). |
| [`NorthStar Energy - NIST CSF 2.0 Gap Analysis Report.pdf`](./NorthStar%20Energy%20-%20NIST%20CSF%202.0%20Gap%20Analysis%20Report.pdf) | Strictly 5-page executive PDF report covering Executive Summary, Methodology & Maturity Model, Function-by-Function Findings with embedded maturity chart, Top 11 High-Risk Gaps, Phased Remediation Roadmap, Audit Evidence Strategy, Framework References, Glossary, and Conclusion. |
| [`NorthStar Energy - NIST CSF 2.0 Gap Analysis Report.docx`](./NorthStar%20Energy%20-%20NIST%20CSF%202.0%20Gap%20Analysis%20Report.docx) | Editable Microsoft Word source of the 5-page executive report. |

---

## Framework References

- **NIST CSF 2.0 (CSWP 29, Feb 2024):** Primary 6-function compliance taxonomy and subcategory outcomes.
- **NIST SP 800-53 Rev. 5:** Security and privacy control implementation and audit-evidence benchmark.
- **NIST SP 800-82 Rev. 3:** Guide to Operational Technology (OT) Security (Purdue Model segmentation, IT/OT DMZ, safe containment).
- **IEC 62443:** Industrial Automation and Control Systems (IACS) zone-and-conduit security standard.
- **CIS Controls v8.1:** Actionable implementation baseline for asset inventory, MFA, patching SLAs, and immutable backups.
- **TSA Security Directives:** Critical energy/pipeline sector expectations for 24-hour incident reporting, segmentation, and monitoring.

---

## Limitations & Assumptions

1. **100% Fictional, AI-Assisted Scope:** NorthStar Energy, its 500-employee refinery environment, baseline scores, and dates are simulated for GRC portfolio demonstration; no real organizational data was used.
2. **Simulated Baseline vs. Projected Maturity:** Current Maturity scores (`1.93` avg) represent a simulated December 2026 baseline. All Target Maturity scores (`3.53` avg) and the `+82.8%` projected improvement are forward-looking estimates contingent on funding, execution, and audit verification.
3. **Audit Evidence Verification Gate:** No subcategory transitions to `Compliant` based on policy existence alone; every control requires independent verification of its defined audit artifacts before formal closure.
4. **Point-in-Time Snapshot:** Ratings reflect a December 2026 snapshot (4 baseline controls completed Nov–Dec 2026; 26 outstanding 2027 actions) and require quarterly POA&M tracking and annual re-assessment.

---

[← Back to Portfolio Overview](../README.md)
