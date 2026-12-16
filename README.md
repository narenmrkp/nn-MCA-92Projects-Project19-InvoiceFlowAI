<div align="center">

<img src="assets/InvoiceFlowAI_Banner.png" alt="InvoiceFlow AI Project 19" width="100%" />

# 🧾 InvoiceFlow AI
### Intelligent Invoice Processing & Agentic Accounts Payable Automation
**PROJECT 19 / 92 · GENAI & AGENTIC AI 04 / 15 · CORPORATE PORTFOLIO 2027**

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-Native-7C3AED?style=for-the-badge) ![OCR](https://img.shields.io/badge/Tesseract-5.3.4-2563EB?style=for-the-badge) ![Vision](https://img.shields.io/badge/SmolVLM-256M-EA580C?style=for-the-badge) ![FastAPI](https://img.shields.io/badge/FastAPI-TestClient-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Gradio](https://img.shields.io/badge/Gradio-6_Tabs-F97316?style=for-the-badge)

![Tests](https://img.shields.io/badge/Tests-187%2F187_PASS-16A34A?style=for-the-badge) ![OCR](https://img.shields.io/badge/Exact_Fields-135%2F135-16A34A?style=for-the-badge) ![Routing](https://img.shields.io/badge/Routing-16%2F16-16A34A?style=for-the-badge) ![Integrity](https://img.shields.io/badge/Evidence_SHA256-25%2F25-7C3AED?style=for-the-badge)

## 👤 Narendra Nandyala

<img src="assets/former-service-india-artwork.png" alt="Government of India former-service illustration" height="95" /> &nbsp; <img src="assets/former-service-ordnance-artwork.png" alt="Ordnance Factories former-service illustration" height="95" />

**Former Jr Works Manager (Group-B Gazetted, Ministry of Defence, Govt of India)**  
Former Government of India / Ordnance Factories professional  
**MCA (Cyber Security) — SRM-IST, Chennai (Pursuing)**

[![Portfolio](https://img.shields.io/badge/Professional_Portfolio-2027-7C3AED?style=for-the-badge)](https://naren-profile2027.netlify.app/) [![GitHub](https://img.shields.io/badge/GitHub-narenmrkp-24292F?style=for-the-badge&logo=github)](https://github.com/narenmrkp)

</div>

> Independent personal portfolio. Former-service graphics are local crops from the author's prior Project 18 portfolio artwork, not verified official logo master files. No official endorsement implied. Actual Colab execution: 16 December 2026 (IST). Synthetic AP demonstration only; no real payment, ERP, vendor bank information or production invoice processing.

---

## 🟣 Executive summary

InvoiceFlow AI is a controlled document intelligence and AP automation prototype. It extracts nine fields from single-line synthetic invoice images using real Tesseract OCR; normalizes monetary amounts to integer minor currency units; validates arithmetic, currency, configured tax, vendor and purchase-order attributes; then routes the document through a native LangGraph workflow. Clean invoices require human review, high-value invoices require a simulated senior reviewer, discrepant invoices are held, and structurally invalid documents cannot be submitted. SmolVLM runs locally on CPU to provide an unverified visual observation, deliberately isolated from extraction and financial routing.

| Business requirement | Implemented control |
|---|---|
| Document intake | 16 synthetic PNG fixtures and optional image upload |
| Structured extraction | 9 fields, integer minor units, missing-field handling |
| Purchase-order matching | Vendor, quantity, unit price, configured tax |
| Financial integrity | Subtotal and total arithmetic checks |
| Human approval | Reviewer or senior reviewer; high value threshold INR 50,000 |
| AP workflow | Workspace-scoped in-memory tickets, idempotency, duplicate checks |
| Audit and API | FastAPI TestClient, audit events, role checks and workspace isolation |

## 🔵 Architecture

```mermaid
flowchart LR
 I[Invoice image] --> E[Tesseract OCR + parser]
 E --> V[AP validation]
 V --> R[Deterministic route]
 R -->|REVIEW| H[Human reviewer]
 R -->|SENIOR_REVIEW| S[Senior reviewer]
 R -->|HOLD| B[On hold]
 R -->|INVALID| X[Reject submission]
 H --> A[Simulated ledger + audit]
 S --> A
 B --> A
 I --> M[Optional CPU SmolVLM]
 M --> O[Advisory observation only]
 classDef p fill:#e9ddff,stroke:#7c3aed,color:#171717;
 classDef g fill:#dcfce7,stroke:#15803d,color:#171717;
 classDef y fill:#fef3c7,stroke:#d97706,color:#171717;
 class E,V,R,M p;
 class H,S,A g;
 class I,B,X,O y;
```

Native LangGraph: Extract → Validate → Route. The surrounding application manages the simulated ticket lifecycle, role checks, audit, and optional vision inference. FastAPI and Gradio wrap shared analysis logic but use separate demonstration ledgers.

## 🟢 Actual user Colab execution

| Metric | Actual result |
|---|---:|
| Synthetic invoices | 16 |
| Exact field checks | 135 / 135 (100%) |
| Correct routes | 16 / 16 |
| Automated tests | **187 PASS · 0 FAIL · 0 SKIP** |
| Mean OCR latency | 1,021.07 ms |
| Mean full deterministic workflow latency | 1,081.11 ms |
| Native LangGraph | Executed |
| SmolVLM | Loaded; actual text generated |
| Evidence hash checks | 25 / 25 |
| UI screenshots | 13 |
| API example responses | 21 |

The field-match denominator includes expected missing-field handling on labeled fixtures (135 assertions across 15 nonblank fixtures); the blank fixture has no field denominator. This is a small synthetic benchmark, not production OCR accuracy. [Raw benchmark](evidence/benchmark.csv) · [Summary](evidence/summary.json) · [Verification](verification.json) · [All tests](evidence/validation_tests.csv).

## 🟠 Routing outcomes

| Route | Count | Behavior |
|---|---:|---|
| REVIEW | 4 | Human reviewer |
| SENIOR_REVIEW | 1 | Senior reviewer required |
| HOLD | 9 | Validation discrepancy; approval blocked |
| INVALID | 2 | Cannot submit |

| Fixture | Scenario | Route |
|---|---|---|
| S01 | Clean standard | REVIEW |
| S02 | Clean alternate vendor | REVIEW |
| S03 | Clean zero-padded quantity layout | REVIEW |
| S04 | High value / senior review | SENIOR_REVIEW |
| S05 | Total mismatch | HOLD |
| S06 | Tax mismatch | HOLD |
| S07 | Quantity mismatch | HOLD |
| S08 | Price mismatch | HOLD |
| S09 | Unknown vendor | HOLD |
| S10 | Unknown PO | HOLD |
| S11 | Missing invoice ID | INVALID |
| S12 | Unsupported currency | HOLD |
| S13 | Subtotal mismatch | HOLD |
| S14 | Vendor / PO mismatch | HOLD |
| S15 | Blank document | INVALID |
| S16 | Clean repeated invoice identity | REVIEW |
 
S16 is a duplicate identity only when submitted to a ledger that already contains S01; extraction itself correctly returns REVIEW.

## 🟡 Human-in-the-loop and access control

- S01: INR 1,475 clean invoice → PENDING_REVIEW → APPROVED_SIMULATION, with audit events.
- S05: INR 1,500 written total vs INR 1,475 calculated → HOLD.
- S04: INR 94,400 → PENDING_SENIOR_REVIEW; ordinary reviewer denied, senior reviewer approved in the UI.
- S16: duplicate identity rejected with 409 when S01 already exists in the same workspace.
- API test fixtures separately demonstrate idempotent replay, request ID collision, 401 missing authentication, 403 role restriction, 404 cross-workspace lookup, 409 illegal transition and 422 invalid submission.
- All approval decisions retain `payment_executed: false`. Public UI role selection is a simulation; it is not production identity authentication. In-memory records are not durable ERP records.

Money is stored as integer minor units; INR 147500 represents INR 1,475.00 (paise). The UI label “cents” is generic and should be interpreted as minor units, not US cents.

## 🔴 Multimodal model evidence

Model: **HuggingFaceTB/SmolVLM-256M-Instruct**. Actual local CPU response: “Fictional Supplier Invoice.” The VLM is advisory only; its output is not trusted for field extraction or financial decisions. T157–T159 confirm native graph, nonempty generated text and route isolation; they do not establish VLM classification accuracy.

## 🟢 FastAPI verification

| Actual API case | HTTP status |
|---|---:|
| health | 200 |
| missing auth | 401 |
| analyze | 200 |
| submit | 200 |
| replay | 200 |
| id conflict | 409 |
| duplicate identity | 409 |
| requester cannot approve | 403 |
| cross workspace review | 404 |
| approved | 200 |
| second review | 409 |
| high value submit | 200 |
| ordinary reviewer blocked | 403 |
| senior rejection | 200 |
| hold submit | 200 |
| hold cannot approve | 409 |
| invalid submit | 422 |
| malformed request | 422 |
| beta independent submit | 200 |
| beta tickets | 200 |
| audit | 200 |
 
[OpenAPI schema](evidence/openapi.json) · [Actual response examples](evidence/api_examples.json) · [Automated audit log](evidence/audit_log.json). The FastAPI endpoints were exercised via TestClient locally, not a public API server. The automated audit snapshot contains five alpha-workspace events, separate from the interactive UI ledger.

## 🟦 Dashboard gallery — verified screenshots

<details >
<summary><b>19.1 · Clean invoice workbench</b></summary>

S01: REVIEW; structured fields and OCR text.

<img src="Project-19-Screenshots/Project-19.1.webp" alt="Clean invoice workbench" width="100%" />

</details>

<details >
<summary><b>19.2 · Evidence and architecture</b></summary>

Native graph, actual runtime summary, downloadable ZIP.

<img src="Project-19-Screenshots/Project-19.2.webp" alt="Evidence and architecture" width="100%" />

</details>

<details >
<summary><b>19.3 · FastAPI and audit</b></summary>

Automated TestClient response examples, replay and duplicate check.

<img src="Project-19-Screenshots/Project-19.3.webp" alt="FastAPI and audit" width="100%" />

</details>

<details >
<summary><b>19.4 · Automated validation</b></summary>

187 PASS; failure and skip table empty.

<img src="Project-19-Screenshots/Project-19.4.webp" alt="Automated validation" width="100%" />

</details>

<details >
<summary><b>19.5 · Benchmark analytics</b></summary>

OCR latency and exact field match; blank fixture N/A.

<img src="Project-19-Screenshots/Project-19.5.webp" alt="Benchmark analytics" width="100%" />

</details>

<details open>
<summary><b>19.6 · Actual vision inference</b></summary>

S01: VLM generated “Fictional Supplier Invoice.” Advisory only.

<img src="Project-19-Screenshots/Project-19.6.webp" alt="Actual vision inference" width="100%" />

</details>

<details >
<summary><b>19.7 · Arithmetic discrepancy</b></summary>

S05: HOLD; 1,500.00 invoice versus expected 1,475.00.

<img src="Project-19-Screenshots/Project-19.7.webp" alt="Arithmetic discrepancy" width="100%" />

</details>

<details >
<summary><b>19.8 · High-value routing</b></summary>

S04: 94,400.00 INR, SENIOR_REVIEW.

<img src="Project-19-Screenshots/Project-19.8.webp" alt="High-value routing" width="100%" />

</details>

<details >
<summary><b>19.9 · Submitted invoice</b></summary>

S01: ticket created with PENDING_REVIEW and payment_executed false.

<img src="Project-19-Screenshots/Project-19.9.webp" alt="Submitted invoice" width="100%" />

</details>

<details open>
<summary><b>19.10 · Simulated approval and audit</b></summary>

S01: reviewer approval; ledger and audit events visible.

<img src="Project-19-Screenshots/Project-19.10.webp" alt="Simulated approval and audit" width="100%" />

</details>

<details >
<summary><b>19.11 · Duplicate prevented</b></summary>

S16: status 409, Duplicate invoice identity. Right panel retains earlier S01 approval.

<img src="Project-19-Screenshots/Project-19.11.webp" alt="Duplicate prevented" width="100%" />

</details>

<details >
<summary><b>19.12 · Senior authority enforced</b></summary>

S04: ordinary reviewer rejected with status 403.

<img src="Project-19-Screenshots/Project-19.12.webp" alt="Senior authority enforced" width="100%" />

</details>

<details open>
<summary><b>19.13 · Senior authorized approval</b></summary>

S04: APPROVED_SIMULATION, payment_executed false.

<img src="Project-19-Screenshots/Project-19.13.webp" alt="Senior authorized approval" width="100%" />

</details>

## 🟣 Execution & reproducibility

The original CPU Colab notebook and Python implementation are private; source is available to recruiters on request. This public repository is an evidence and documentation package, not an independently runnable source distribution.

For authorized source recipients: open the supplied single-cell notebook in a fresh Colab CPU runtime, run setup (independent Tesseract and font installation), allow the public SmolVLM model to download, run automated benchmarks and tests, then open the Gradio link. Choose built-in synthetic fixtures; do not upload real invoices. Public Colab share URLs are temporary. Download the evidence from Tab 06 before ending the runtime.

| Component | Colab version |
|---|---|
| langgraph | 1.2.25 |
| gradio | 6.17.3 |
| fastapi | 0.165.0 |
| httpx | 0.29.0 |
| pandas | 2.2.3 |
| pillow | 12.3.0 |
| transformers | 4.57.6 |
| torch | 2.14.1+cpu |
 
## 📦 Repository contents

```text
README.md
assets/                          Local banner and prior portfolio illustrations
Project-19-Screenshots/          13 actual UI screenshots
evidence/                        Actual Colab outputs, 16 fixtures and SHA-256 manifest
Project19_InvoiceFlowAI_Evidence.zip
Project19_InvoiceFlowAI_Execution_Report.html
verification.json
```

## ⚠️ Scope and limitations

Single-line, synthetic invoice images only; small labeled test dataset with no real-world generalization. Optional model inference is advisory and CPU-dependent. No PDF ingestion, ERP integration, bank account processing, payment execution, production credentials, durable database, production identity system or formal security certification. The source is private. An OCR match does not validate business authenticity. Financial rules are fictional training configuration and must not be interpreted as tax/legal advice.

**Author:** Narendra Nandyala | Former Jr Works Manager (Group-B Gazetted, Ministry of Defence, Govt of India) | MCA (Cyber Security), SRM-IST (Pursuing).
