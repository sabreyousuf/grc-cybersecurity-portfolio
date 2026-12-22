[← Back to Portfolio Overview](../README.md)

# Project 03: Third-Party Vendor Risk Assessment (TPRM) — NorthStar Energy

**Author:** Sabre Yousuf | GRC Portfolio Project  
**Assessment Date:** December 2026 (Simulated Baseline)  
**Frameworks Referenced:** NIST SP 800-161 Rev. 1 • NIST CSF 2.0 (`GV.SC`) • AICPA Trust Services Criteria (SOC 2 Type II) • SIG Lite (Shared Assessments) • ISO/IEC 27001:2022 • IEC 62443-2-4

> **Portfolio Disclosure:** This is a **100% fictional, AI-assisted portfolio project** created strictly for Governance, Risk, and Compliance (GRC) demonstration purposes. *NorthStar Energy* (500-employee U.S. oil refinery), all three assessed vendors (*ApexCloud HR & Payroll Systems*, *PetroFlow Industrial Telemetry Corp.*, and *QuickHaul Logistics & Fleet Portal*), simulated SOC 2 Type II reports, questionnaire responses, and projected post-remediation scores are **100% fictional**. Simulated December 2026 baseline findings are clearly separated from projected post-remediation estimates throughout all deliverables.

---

## Dashboard Preview

![NorthStar Energy Third-Party Vendor Risk Comparison Dashboard](./screenshots/vendor-comparison-dashboard.png)

---

## Project Objectives

1. **Operationalize Third-Party Risk Management (TPRM):** Close high-risk supply chain gaps identified in Project 01 (`RSK-07`: Third-Party Vendor Data Breaches; `RSK-11`: Unsecured OT/SCADA Remote Access) and Project 02 (`GV.SC-03`: TPRM Integration) through a structured pre-onboarding due diligence program.
2. **Build a Transparent, Live-Formula Weighted Scoring Engine:** Evaluate **40 security controls** across **6 weighted risk domains** (`100%` total weight) on a `0–5` maturity scale, using live Excel `AVERAGEIF` formulas to compute Weighted Compliance % (`0–100%`), Derived Vendor Risk Scores (`100 − Compliance %`), and automated decision outcomes.
3. **Demonstrate Full Decision Governance & Simulated SOC 2 Type II Review:** Assess three distinct vendor archetypes—Corporate SaaS PII, OT/SCADA Predictive Telemetry, and Fuel Dispatch Logistics—producing one vendor for each formal TPRM outcome (**Approved**, **Conditionally Approved**, and **Rejected**), complete with simulated SOC 2 exceptions, Bridge Letters, and Complementary User Entity Controls (CUECs).
4. **Deliver Executive & Technical Artifacts:** Provide a 5-tab live-formula Excel workbook with 3 native charts and a strictly 5-page executive report (Word & PDF).

---

## Methodology & Weighted Scoring Model

- **Six Weighted Security Domains (40 Questions • 100% Total Weight):**
  1. **SOC 2 & Governance Assurance** — **15%** (`Q-01`–`Q-06`)
  2. **Access Controls & Identity Management** — **20%** (`Q-07`–`Q-14`)
  3. **Encryption & Data Security** — **20%** (`Q-15`–`Q-21`)
  4. **Incident Response & Monitoring** — **15%** (`Q-22`–`Q-28`)
  5. **Data Privacy & Regulatory Compliance** — **15%** (`Q-29`–`Q-34`)
  6. **Business Continuity & Disaster Recovery** — **15%** (`Q-35`–`Q-40`)
- **Maturity Scale (`0–5`) & Formula Architecture:**
  - `0 = Non-Existent`, `1 = Ad Hoc`, `2 = Partial`, `3 = Defined`, `4 = Managed`, `5 = Strong / Verified`.
  - `Domain Compliance % = AVERAGEIF(Domain Scores) / 5`
  - `Overall Weighted Compliance % = SUM(Domain Compliance % × Domain Weight)`
  - `Derived Vendor Risk Score = (1 − Overall Weighted Compliance %) × 100`
- **Automated Risk Tier & Decision Thresholds:**
  - **Low Risk** (`Compliance ≥ 80.0%` / `Risk Score ≤ 20.0`) → **Approved**
  - **Medium Risk** (`Compliance 60.0%–79.9%` / `Risk Score 20.1–40.0`) → **Conditionally Approved** (mandatory 30/60-day contractual conditions & audit gates)
  - **High Risk** (`Compliance < 60.0%` / `Risk Score > 40.0`) → **Rejected**

---

## Key Simulated Findings & Formal Decisions

| Vendor ID & Name | Service Type & Scoped Assets | Simulated SOC 2 Type II Status | Current Weighted Compliance % | Derived Risk Score | Risk Tier | Formal Decision | Projected Post-Remediation %* |
|---|---|---|---:|---:|:---:|:---:|---:|
| **VND-01:** ApexCloud HR & Payroll Systems | Cloud SaaS HR/Payroll (`AST-13` Employee PII) | Unmodified (0 Exceptions + Valid Dec 2026 Bridge Letter) | **96.6%** | **3.4** | Low Risk | **Approved** | **96.6%** *(Maintained)* |
| **VND-02:** PetroFlow Industrial Telemetry Corp. | OT/SCADA Predictive Telemetry (`AST-07`, `AST-10`, `AST-14`) | SOC 2 Type II with **2 Exceptions** (OT Jump-Host MFA + Overdue Q3 UAR) | **71.7%** | **28.3** | Medium Risk | **Conditionally Approved** | **81.9%\*** *(Projected, Risk 18.1)* |
| **VND-03:** QuickHaul Logistics & Fleet Portal | Fuel Dispatch & Contractor Portal (`AST-14`, `AST-04`) | **NONE** — Unsigned Self-Attestation Only | **22.4%** | **77.6** | High Risk | **Rejected** | **N/A** *(Rejected)* |
| **PORTFOLIO AVERAGE** | **3 Vendors • 40 Controls Evaluated** | **2 Audited / 1 Unaudited** | **63.6%** | **36.4** | **1L / 1M / 1H** | **1 App / 1 Cond / 1 Rej** | **89.3%\*** *(VND-01 & 02)* |

*\*VND-02's Projected Post-Remediation Compliance Score (`81.9%`, `+10.2%` projected gain, Projected Risk `18.1`) is a forward-looking estimate strictly contingent on completing four mandatory 30/60-day contractual security conditions verified with independent audit artifacts prior to production OT access.*

---

## Recommendations

1. **VND-01 (ApexCloud HR & Payroll) — Approve & Monitor Annually:** Proceed with onboarding; verify NorthStar's internal Complementary User Entity Controls (SSO/MFA enforcement and timely offboarding) and schedule annual SOC 2 Type II + Bridge Letter re-review.
2. **VND-02 (PetroFlow Industrial Telemetry) — Enforce 30/60-Day Contractual OT Gates (`COND-01`–`COND-04`):** Permit limited non-production staging only until PetroFlow delivers verified evidence for: (1) OT jump-host MFA + retirement of shared `ot_maint` credentials, (2) time-bound Privileged Remote Access with video session recording, (3) signed Bridge Letter + clean Q1 2027 User Access Review, and (4) 24-hour breach notification SLA + SIEM log forwarding.
3. **VND-03 (QuickHaul Logistics & Fleet Portal) — Reject & Select Compliant Alternative:** Formally deny production integration due to critical deficiencies across all six domains (22.4% compliance, no SOC 2 audit, missing encryption/MFA/IRP). Require any future re-evaluation to include an independent SOC 2 Type II report and third-party penetration test.

---

## Deliverables

| File | Description |
|---|---|
| [`NorthStar Energy - Third-Party Vendor Risk Assessment.xlsx`](./NorthStar%20Energy%20-%20Third-Party%20Vendor%20Risk%20Assessment.xlsx) | 5-tab live-formula Excel workbook (`Overview & Methodology`, `Vendor Profiles & Decisions`, `40-Question Assessment`, `SOC 2 & Weighted Scoring`, and `Vendor Comparison Dashboard` with 3 native charts and 0 formula errors). |
| [`NorthStar Energy - Vendor Risk Assessment Report.pdf`](./NorthStar%20Energy%20-%20Vendor%20Risk%20Assessment%20Report.pdf) | Strictly 5-page executive PDF report covering Executive Summary, TPRM Methodology & Weighted Scoring Model, Vendor-by-Vendor Findings & Simulated SOC 2 Review with embedded comparison chart, Approval Decisions & 30/60-Day Contractual Conditions, Framework References, Glossary, and Conclusion. |
| [`NorthStar Energy - Vendor Risk Assessment Report.docx`](./NorthStar%20Energy%20-%20Vendor%20Risk%20Assessment%20Report.docx) | Editable Microsoft Word source of the 5-page executive report. |

---

## Framework References

- **NIST SP 800-161 Rev. 1:** Cybersecurity Supply Chain Risk Management (C-SCRM) lifecycle practices for vendor tiering, pre-onboarding due diligence, and continuous monitoring.
- **NIST CSF 2.0 (CSWP 29, Feb 2024):** Govern → Supply Chain Risk Management (`GV.SC-03`, `GV.SC-05`, `GV.SC-06`, `GV.SC-08`, `GV.SC-09`) and cross-function control mappings.
- **AICPA Trust Services Criteria (SOC 2 Type II):** Independent CPA attestation across Security, Availability, Confidentiality, Processing Integrity, and Privacy, plus Bridge Letters and CUECs.
- **SIG Lite (Shared Assessments):** Standardized vendor due diligence taxonomy adapted into NorthStar's 40-question, 6-domain assessment workbook.
- **ISO/IEC 27001:2022 & IEC 62443-2-4:** Supplier security governance (`Annex A.5.19–A.5.22`) and industrial automation/OT service-provider remote access controls.

---

## Limitations & Assumptions

1. **100% Fictional, AI-Assisted Scope & Simulated Evidence:** NorthStar Energy, ApexCloud, PetroFlow, QuickHaul, SOC 2 Type II reports, and control findings are simulated for GRC portfolio demonstration; no real organizational data was used.
2. **Point-in-Time Assessment (December 2026):** Scores reflect simulated vendor posture as of December 2026 and require ongoing annual SOC 2 re-reviews, semi-annual OT access audits, and continuous monitoring.
3. **Questionnaire Self-Attestation Limitation:** Vendor self-attestations alone can mask operational drift ("paper compliance"); scores ≥4 require independent audit artifacts (SOC 2 Type II, third-party pen test letters, DR failover logs, COI certificates).
4. **Projected Post-Remediation Gating:** VND-02's projected post-remediation score (`81.9%`) is an estimate and does not elevate the vendor's risk tier until all 30/60-day contractual security gates are independently verified.

---

[← Back to Portfolio Overview](../README.md)
