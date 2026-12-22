[← Back to Portfolio Overview](../README.md)

# Project 04: AI Governance Assessment (NIST AI RMF 1.0) — NorthStar Energy

**Author:** Sabre Yousuf | GRC Portfolio Project  
**Assessment Date:** December 2026 (Simulated Baseline)  
**Frameworks Referenced:** NIST AI RMF 1.0 (AI 100-1) • NIST AI 600-1 (GenAI Profile) • ISO/IEC 42001:2023 • EU AI Act (Benchmark) • NIST CSF 2.0 • NIST SP 800-82 Rev. 3

> **Portfolio Disclosure:** This is a **100% fictional, AI-assisted portfolio project** created strictly for Governance, Risk, and Compliance (GRC) demonstration purposes. *NorthStar Energy* (500-employee U.S. oil refinery), all 10 AI use cases (`AI-01`–`AI-10`), December 2026 baseline risk scores, NIST AI RMF maturity ratings, and the AI Acceptable Use Policy (`POL-AI-001`) are **100% fictional**. Simulated December 2026 baseline findings are explicitly separated from projected post-mitigation residual risk estimates throughout all deliverables.

---

## Dashboard Preview

![NorthStar Energy Executive AI Governance and Risk Dashboard](./screenshots/ai-risk-dashboard.png)

---

## Project Objectives

1. **Operationalize NIST AI RMF 1.0 Across IT, Corporate & OT/SCADA Environments:** Evaluate **10 fictional refinery AI use cases** (`AI-01`–`AI-10`) and **16 governance controls** (4 per function across **Govern**, **Map**, **Measure**, and **Manage**) directly linked to Project 01's Assets (`AST-01`–`AST-14`) & Risks (`RSK-01`–`RSK-20`), Project 02's NIST CSF 2.0 controls, and Project 03's Vendors (`VND-01` ApexCloud, `VND-02` PetroFlow).
2. **Apply a Transparent 5-Dimension Risk Scoring Model:** Score every AI use case on a `1–5` scale across **Privacy**, **Bias**, **Security**, **Accuracy**, and **Regulatory** (`Composite Score = SUM`, range `5–25`), producing live-formula **Approved (3)**, **Conditionally Approved (5)**, and **Rejected / Prohibited (2)** governance decisions.
3. **Establish Enforceable Enterprise AI Policy & Audit Gates:** Author a standalone 2-page **AI Acceptable Use Policy (`POL-AI-001`)** enforcing zero-data-retention (ZDR) enterprise tenants, Purview DLP, independent EEOC disparate-impact bias audits, mandatory human-in-the-loop (HITL) oversight, and a non-negotiable OT/SCADA autonomous-control prohibition.
4. **Deliver Executive & Technical Artifacts:** Produce a 5-tab live-formula Excel workbook with 3 native charts, a strictly 5-page executive report (Word & PDF), and a standalone 2-page AI Acceptable Use Policy (Word & PDF).

---

## NIST AI RMF 1.0 Methodology & 5-Dimension Scoring Model

- **NIST AI RMF 1.0 Core Functions (16 Mapped Controls, 0–5 Maturity Scale):**
  - **GOVERN (4 controls):** Simulated Baseline `2.25` → Projected Target `4.00` (`+1.75` / `+77.8%`)
  - **MAP (4 controls):** Simulated Baseline `1.75` → Projected Target `3.75` (`+2.00` / `+114.3%`)
  - **MEASURE (4 controls):** Simulated Baseline `1.50` → Projected Target `3.75` (`+2.25` / `+150.0%`) — *largest baseline deficit*
  - **MANAGE (4 controls):** Simulated Baseline `1.75` → Projected Target `3.75` (`+2.00` / `+114.3%`)
  - **Portfolio Average:** Simulated Baseline **`1.81`** → Projected Target **`3.81`** (`+2.00` / **`+110.3%`** *projected gain*)
- **Five-Dimension Composite Formula (`5–25` Scale):**
  - `Composite AI Risk Score = SUM(Privacy, Bias, Security, Accuracy, Regulatory)` (each `1–5`).
  - **Low Risk (`5–11`)** → **Approved**
  - **Medium Risk (`12–18`)** → **Conditionally Approved** (mandatory audit-verified mitigation gates)
  - **High Risk (`19–25`)** → **Rejected / Prohibited** (blocked under `POL-AI-001`)

---

## Key Simulated Findings & AI Use Case Decisions (`AI-01`–`AI-10`)

| Use Case ID | AI Use Case Name & Scoped Assets / Vendors | Priv | Bias | Sec | Acc | Reg | Current Composite (Sim.) | Risk Tier | Formal Decision | Projected Residual* |
|---|---|---:|---:|---:|---:|---:|---:|:---:|:---:|---:|
| **AI-01** | Internal IT & Policy Knowledge Chatbot (`AST-01`, `AST-04`) | 2 | 1 | 2 | 2 | 1 | **8** | Low | **Approved** | **7** (Low) |
| **AI-02** | SOC Alert Triage & Log Correlation Assistant (`AST-03`, `AST-04`, `AST-10`) | 2 | 1 | 3 | 2 | 2 | **10** | Low | **Approved** | **8** (Low) |
| **AI-03** | Automated Invoice & Purchase Order OCR (`AST-04`) | 2 | 1 | 2 | 2 | 2 | **9** | Low | **Approved** | **7** (Low) |
| **AI-04** | OT Predictive Pump & Compressor Maintenance ML (`VND-02` PetroFlow / `AST-07`, `AST-10`) | 1 | 1 | 5 | 4 | 4 | **15** | Medium | **Conditionally Approved** | **9** (Low) |
| **AI-05** | Enterprise GenAI Copilot for Email & Reports (`AST-01`, `AST-03`, `AST-06`) | 4 | 2 | 4 | 3 | 3 | **16** | Medium | **Conditionally Approved** | **10** (Low) |
| **AI-06** | Refinery Perimeter CCTV CV Safety Monitor (`AST-11`, `AST-12`) | 4 | 3 | 3 | 3 | 3 | **16** | Medium | **Conditionally Approved** | **10** (Low) |
| **AI-07** | HR Résumé Screening & Candidate Ranking Assistant (`VND-01` ApexCloud / `AST-13`) | 4 | 5 | 2 | 3 | 4 | **18** | Medium | **Conditionally Approved** | **11** (Low) |
| **AI-08** | Third-Party Contract & Vendor NDA Summarizer (`AST-04`, `AST-14`) | 3 | 1 | 3 | 3 | 3 | **13** | Medium | **Conditionally Approved** | **8** (Low) |
| **AI-09** | Autonomous OT/SCADA Valve & Pressure Control AI (`AST-07`, `AST-08`, `AST-09`) | 3 | 2 | 5 | 5 | 5 | **20** | High | **Rejected** | **N/A** *(Prohibited)* |
| **AI-10** | Unvetted Public Free-Tier GenAI for PII & Refinery P&IDs (`AST-01`, `AST-04`, `AST-13`) | 5 | 3 | 5 | 4 | 5 | **22** | High | **Rejected** | **N/A** *(Prohibited)* |
| **AVG** | **Portfolio Average (All 10 Sim. = 14.70 \| Deployable 8: 13.13 → 8.75\*)** | **3.00** | **2.00** | **3.40** | **3.10** | **3.20** | **14.70** | **3L / 5M / 2H** | **3 App / 5 Cond / 2 Rej** | **8.75\*** *(−33.3%)* |

*\*Projected Residual Scores (`8.75` avg across the 8 deployable systems `AI-01`–`AI-08`, representing a **33.3% projected risk reduction** from their `13.13` simulated baseline) are forward-looking estimates contingent on completing and independently verifying all mandatory mitigations. Rejected use cases (`AI-09`, `AI-10`) remain permanently blocked (`N/A`).*

- **Highest-Risk Dimension:** **Security (`3.40 / 5.00`)**, followed closely by **Regulatory (`3.20`)**, **Accuracy (`3.10`)**, **Privacy (`3.00`)**, and **Bias (`2.00`)**.

---

## Recommendations

1. **Immediate (0–30 Days — Policy & Technical Enforcement):** Ratify and publish **`POL-AI-001` (AI Acceptable Use Policy)**, enforce firewall/DLP blocks against unvetted public GenAI tools (`AI-10`), and codify the permanent prohibition on autonomous AI control over OT/SCADA valves and safety systems (`AI-09`).
2. **Short-Term (30–60 Days — Conditional Approval Gates):** Require signed Zero-Data-Retention (ZDR) DPAs and Purview DLP controls before broad rollout of Enterprise Copilot (`AI-05`) and Contract Summarizer (`AI-08`), enforce unidirectional read-only OT DMZ telemetry for PetroFlow Predictive ML (`AI-04`), and disable biometric/facial recognition on perimeter CCTV analytics (`AI-06`).
3. **Medium-Term (60–90 Days — Bias Audits & RMF Measure Maturity):** Complete an independent EEOC disparate-impact bias audit with human-in-the-loop (HITL) sign-off prior to activating HR Résumé Screening (`AI-07`), and establish quarterly AI model-drift, hallucination, and governance board reviews to close the **Measure (1.50 → 3.75)** maturity gap.

---

## Deliverables

| File | Description |
|---|---|
| [`NorthStar Energy - AI Governance Assessment.xlsx`](./NorthStar%20Energy%20-%20AI%20Governance%20Assessment.xlsx) | 5-tab live-formula Excel workbook (`Overview & NIST AI RMF`, `AI Risk Register`, `NIST AI RMF Mapping`, `Acceptable Use Policy`, and `AI Risk Dashboard` with 3 native charts and 0 formula errors). |
| [`NorthStar Energy - AI Governance Assessment Report.pdf`](./NorthStar%20Energy%20-%20AI%20Governance%20Assessment%20Report.pdf) | Strictly 5-page executive PDF report covering Executive Summary, NIST AI RMF 1.0 Methodology, 10-Use-Case Findings with embedded chart, Approval Decisions & 30/60/90-Day Roadmap, Framework References, AI Glossary, and Conclusion. |
| [`NorthStar Energy - AI Governance Assessment Report.docx`](./NorthStar%20Energy%20-%20AI%20Governance%20Assessment%20Report.docx) | Editable Microsoft Word source of the 5-page executive report. |
| [`NorthStar Energy - AI Acceptable Use Policy.pdf`](./NorthStar%20Energy%20-%20AI%20Acceptable%20Use%20Policy.pdf) | Standalone 2-page executive corporate policy (`POL-AI-001`) covering Permitted/Restricted/Prohibited AI tiers, Data Privacy & ZDR rules, OT/SCADA safety red lines, HITL, Shadow AI prohibition, 1-hour incident reporting, and enforcement. |
| [`NorthStar Energy - AI Acceptable Use Policy.docx`](./NorthStar%20Energy%20-%20AI%20Acceptable%20Use%20Policy.docx) | Editable Microsoft Word source of the standalone AI Acceptable Use Policy. |

---

## Framework References

- **NIST AI RMF 1.0 (AI 100-1):** Primary AI risk management lifecycle framework (Govern, Map, Measure, Manage).
- **NIST AI 600-1 (Generative AI Profile):** Specific controls for GenAI confabulation/hallucination, data privacy leakage, and prompt injection.
- **ISO/IEC 42001:2023:** Artificial Intelligence Management System (AIMS) standard for enterprise governance and annual reviews.
- **EU AI Act (Reference Benchmark):** International risk-tier benchmark informing prohibitions on uncontrolled critical-infrastructure/biometric AI and HR bias audits.
- **NIST CSF 2.0 & NIST SP 800-82 Rev. 3:** Cross-mapped to Projects 01–03 for Purdue Model IT/OT DMZ isolation and supply-chain governance (`GV.SC`).

---

## Limitations & Assumptions

1. **100% Fictional, AI-Assisted Scope:** NorthStar Energy, its 500 employees, 10 AI use cases, scores, and `POL-AI-001` are simulated for GRC portfolio demonstration; no real refinery or employee data was used.
2. **Simulated Baseline vs. Projected Estimates:** Current composite scores (`14.70` all 10 / `13.13` deployable 8) and RMF maturity (`1.81`) represent a simulated December 2026 baseline. Projected Residual scores (`8.75`, `−33.3%`) and Target Maturity (`3.81`, `+110.3%`) are forward-looking estimates contingent on technical implementation and independent audit verification.
3. **Qualitative Scoring Boundary:** The 1–5 ordinal dimensions provide structured risk prioritization across IT, HR, and OT but do not replace quantitative financial loss modeling (FAIR) or formal process-safety HAZOP/LOPA engineering reviews.
4. **Point-in-Time Snapshot (December 2026):** AI models, vendor terms, and regulatory rules evolve rapidly; quarterly model-drift reviews and annual AI Governance Board re-assessments are required.

---

[← Back to Portfolio Overview](../README.md)
