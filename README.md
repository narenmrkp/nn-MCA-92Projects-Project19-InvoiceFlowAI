<div align="center">

# 🧾 InvoiceFlow AI
### Intelligent Invoice Processing & Agentic Accounts Payable Automation
**PROJECT 19 / 92 · GENAI & AGENTIC AI 04 / 15 · CORPORATE PORTFOLIO 2027**

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-Native-7C3AED?style=for-the-badge) ![OCR](https://img.shields.io/badge/Tesseract-5.3.4-2563EB?style=for-the-badge) ![Vision](https://img.shields.io/badge/SmolVLM-256M-EA580C?style=for-the-badge) ![FastAPI](https://img.shields.io/badge/FastAPI-TestClient-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Gradio](https://img.shields.io/badge/Gradio-6_Tabs-F97316?style=for-the-badge)

![Tests](https://img.shields.io/badge/Tests-187%2F187_PASS-16A34A?style=for-the-badge) ![OCR](https://img.shields.io/badge/Exact_Fields-135%2F135-16A34A?style=for-the-badge) ![Routing](https://img.shields.io/badge/Routing-16%2F16-16A34A?style=for-the-badge) ![Integrity](https://img.shields.io/badge/Evidence_SHA256-25%2F25-7C3AED?style=for-the-badge)

![Former service](https://img.shields.io/badge/Former_Service-Govt_of_India-FF9933?style=for-the-badge) ![Ordnance Factories](https://img.shields.io/badge/Former_Service-Ordnance_Factories-138808?style=for-the-badge)

## 👤 Author — Narendra Nandyala

<img src="https://images.openai.com/static-rsc-4/ZdVwGmOoBaPXEub0ZgLNbB6iLiMuv-NvXBIRg4JlPQ9WlFNgfYW4EW6yjGMA5HJguTxhDLuzMCYOmhvWxENzFoNRiRlHFNmm6vr1CTIBs2saxo703xyhXRaugeNgMApaaf43PE8ScsJXTeAI0AF-d9YBJNxMa7yYwag6bwJ8tzs?purpose=inline" alt="Indian National Emblem" width="90" /> &nbsp; &nbsp; <img src="https://images.openai.com/static-rsc-4/hDqRg0U15a-dAR4w4Uxq3ScU5IajI3SW9LFUVTCiKQFW5ylN0FVDcztN3bcqtANGm9gN5qPS3qAVtpBkz9KoLH3pFp1QiMhK5ASx4lKIZW06-ckxx9ZfjhfIdu7sqwy3pqtq6lWf11F2UsYAS8BDfIG8O-gAkiYG2jZSz7WNUMs?purpose=inline" alt="Ordnance Factories insignia" width="90" />

**Former Jr Works Manager (Group-B Gazetted, Ministry of Defence, Govt of India)**  
Former Government of India / Ordnance Factories professional  
**MCA (Cyber Security) — SRM-IST, Chennai (Pursuing)**

[![Portfolio](https://img.shields.io/badge/Professional_Portfolio-2027-7C3AED?style=for-the-badge)](https://naren-profile2027.netlify.app/) [![GitHub](https://img.shields.io/badge/GitHub-narenmrkp-24292F?style=for-the-badge&logo=github)](https://github.com/narenmrkp)

</div>

> Independent personal portfolio. Former government employment is biographical, not official endorsement. The two emblem image URLs are the same as the working Project 91 README. Actual Colab execution: 16 December 2026 (IST). Synthetic AP demonstration only; no real payment, ERP, vendor bank information or production invoice processing.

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

## 🔵 System Architecture

```mermaid
flowchart TD
    A["Synthetic invoice image"] --> B["Tesseract OCR + field extraction"]
    B --> C["AP validation: arithmetic, tax, vendor and PO"]
    C --> D{"Deterministic routing"}
    D -->|"REVIEW"| E["Pending human review"]
    D -->|"SENIOR_REVIEW"| F["Pending senior review"]
    D -->|"HOLD"| G["Held invoice: approval blocked"]
    D -->|"INVALID"| H["Invalid invoice: submission rejected"]
    E --> I["Reviewer decision"]
    F --> I
    I --> J["Simulated ticket ledger + audit events"]
    G --> J
    A -.-> K["Optional CPU SmolVLM"]
    K -.-> L["Advisory observation only"]
    J --> M["Gradio dashboard + FastAPI evidence"]
    classDef intake fill:#FFF1C2,stroke:#D97706,stroke-width:2px,color:#78350F;
    classDef agent fill:#E9DDFF,stroke:#7C3AED,stroke-width:2px,color:#3B0764;
    classDef router fill:#FDE68A,stroke:#EA580C,stroke-width:2px,color:#7C2D12;
    classDef approve fill:#DCFCE7,stroke:#059669,stroke-width:2px,color:#14532D;
    classDef exception fill:#FEE2E2,stroke:#DC2626,stroke-width:2px,color:#7F1D1D;
    classDef evidence fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#1E3A8A;
    classDef advisory fill:#FCE7F3,stroke:#DB2777,stroke-width:2px,color:#831843;
    class A intake;
    class B,C agent;
    class D router;
    class E,F,I approve;
    class G,H exception;
    class J,M evidence;
    class K,L advisory;
```

| 🟣 Extraction | 🟠 Validation | 🟢 Workflow | 🔵 Evidence |
|---|---|---|---|
| Tesseract OCR | AP arithmetic | Human review | Gradio 6 tabs |
| 9 structured fields | Vendor / PO matching | Senior approval | FastAPI TestClient |
| Optional SmolVLM advisory | Configured tax checks | Duplicate prevention | SHA-256 manifest |

Native LangGraph: Extract → Validate → Route. The surrounding application manages the simulated ticket lifecycle, role checks, audit, and optional vision inference. FastAPI and Gradio wrap shared analysis logic but use separate demonstration ledgers. The dashed branch is advisory only; it never controls routing. REVIEW, SENIOR_REVIEW, HOLD and INVALID are the actual route identifiers.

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
| UI screenshots | 14 |
| API example responses | 21 |

The field-match denominator includes expected missing-field handling on labeled fixtures (135 assertions across 15 nonblank fixtures); the blank fixture has no field denominator. This is a small synthetic benchmark, not production OCR accuracy. [Download actual Colab evidence (benchmark, run summary, test CSV, manifest and model outputs)](Project19_InvoiceFlowAI_Evidence.zip) · [Corporate execution report](Project19_InvoiceFlowAI_Execution_Report.html).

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
 
OpenAPI schema, all 21 API example responses and automated audit log are included in the [original evidence ZIP](Project19_InvoiceFlowAI_Evidence.zip). The FastAPI endpoints were exercised via TestClient locally, not a public API server. The automated audit snapshot contains five alpha-workspace events, separate from the interactive UI ledger.

## 🟣 Actual application screenshots

### 01. Clean invoice workbench

S01: REVIEW; structured fields and OCR text.

![Clean invoice workbench](Project-19-Screenshots/Project-19.1.png)


### 02. Evidence and architecture

Native graph, actual runtime summary, downloadable ZIP.

![Evidence and architecture](Project-19-Screenshots/Project-19.2.png)


### 03. FastAPI and audit

Automated TestClient response examples, replay and duplicate check.

![FastAPI and audit](Project-19-Screenshots/Project-19.3.png)


### 04. Automated validation

187 PASS; failure and skip table empty.

![Automated validation](Project-19-Screenshots/Project-19.4.png)


### 05. Benchmark analytics

OCR latency and exact field match; blank fixture N/A.

![Benchmark analytics](Project-19-Screenshots/Project-19.5.png)


### 06. Actual vision inference

S01: VLM generated “Fictional Supplier Invoice.” Advisory only.

![Actual vision inference](Project-19-Screenshots/Project-19.6.png)


### 07. Arithmetic discrepancy

S05: HOLD; 1,500.00 invoice versus expected 1,475.00.

![Arithmetic discrepancy](Project-19-Screenshots/Project-19.7.png)


### 08. High-value routing

S04: 94,400.00 INR, SENIOR_REVIEW.

![High-value routing](Project-19-Screenshots/Project-19.8.png)


### 09. Submitted invoice

S01: ticket created with PENDING_REVIEW and payment_executed false.

![Submitted invoice](Project-19-Screenshots/Project-19.9.png)


### 10. Simulated approval and audit

S01: reviewer approval; ledger and audit events visible.

![Simulated approval and audit](Project-19-Screenshots/Project-19.10.png)


### 11. Duplicate prevented

S16: status 409, Duplicate invoice identity. Right panel retains earlier S01 approval.

![Duplicate prevented](Project-19-Screenshots/Project-19.11.png)


### 12. Senior authority enforced

S04: ordinary reviewer rejected with status 403.

![Senior authority enforced](Project-19-Screenshots/Project-19.12.png)


### 13. Senior authorized approval

S04: APPROVED_SIMULATION, payment_executed false.

![Senior authorized approval](Project-19-Screenshots/Project-19.13.png)


### 14. Senior decision and workspace ledger

S04 submission and senior simulated approval; the visible ledger/audit table still shows the previously refreshed S01 entries. No actual payment was executed.

![Senior review decision and ledger](Project-19-Screenshots/Project-19.14.png)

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
LICENSE
Project-19-Screenshots/          14 actual UI screenshots (.png)
Project19_InvoiceFlowAI_Evidence.zip
Project19_InvoiceFlowAI_Execution_Report.html
```

## ⚠️ Scope and limitations

Single-line, synthetic invoice images only; small labeled test dataset with no real-world generalization. Optional model inference is advisory and CPU-dependent. No PDF ingestion, ERP integration, bank account processing, payment execution, production credentials, durable database, production identity system or formal security certification. The source is private. An OCR match does not validate business authenticity. Financial rules are fictional training configuration and must not be interpreted as tax/legal advice.

**Author:** Narendra Nandyala | Former Jr Works Manager (Group-B Gazetted, Ministry of Defence, Govt of India) | MCA (Cyber Security), SRM-IST (Pursuing).
