<div align="center">

<img src="assets/DataTrustAI_Banner.svg" alt="DataTrust AI — Project 90" width="100%" />

# 🛡️ DataTrust AI
### Enterprise Synthetic Data Generation, Data Quality & Privacy Engineering Platform
**PROJECT 90 / 92 · DATA ENGINEERING & DATAOPS · CORPORATE PORTFOLIO 2027**

![Python](https://img.shields.io/badge/Python-CPU-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Faker](https://img.shields.io/badge/Faker-Synthetic_Data-7C3AED?style=for-the-badge) ![Pandas](https://img.shields.io/badge/Pandas-Quality_Gates-150458?style=for-the-badge&logo=pandas&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-SQL_Analytics-003B57?style=for-the-badge&logo=sqlite)

![Tests](https://img.shields.io/badge/Colab_Tests-46%2F46_PASS-16A34A?style=for-the-badge) ![Data](https://img.shields.io/badge/Raw_Rows-5100-2563EB?style=for-the-badge) ![Quarantine](https://img.shields.io/badge/Quarantine-400-DC2626?style=for-the-badge) ![Privacy](https://img.shields.io/badge/Consent_Eligible-3760-059669?style=for-the-badge)

![FastAPI](https://img.shields.io/badge/FastAPI-5_Endpoints-009688?style=for-the-badge&logo=fastapi) ![Gradio](https://img.shields.io/badge/Gradio-6_Tabs-EA580C?style=for-the-badge) ![Status](https://img.shields.io/badge/Colab-46%2F46_PASS-16A34A?style=for-the-badge)

![Former service](https://img.shields.io/badge/Former_Service-Govt_of_India-FF9933?style=for-the-badge) ![Ordnance Factories](https://img.shields.io/badge/Former_Service-Ordnance_Factories-138808?style=for-the-badge)

## 👤 Author — Narendra Nandyala

<img src="https://images.openai.com/static-rsc-4/ZdVwGmOoBaPXEub0ZgLNbB6iLiMuv-NvXBIRg4JlPQ9WlFNgfYW4EW6yjGMA5HJguTxhDLuzMCYOmhvWxENzFoNRiRlHFNmm6vr1CTIBs2saxo703xyhXRaugeNgMApaaf43PE8ScsJXTeAI0AF-d9YBJNxMa7yYwag6bwJ8tzs?purpose=inline" alt="Indian National Emblem" width="90" /> &nbsp; &nbsp; <img src="https://images.openai.com/static-rsc-4/hDqRg0U15a-dAR4w4Uxq3ScU5IajI3SW9LFUVTCiKQFW5ylN0FVDcztN3bcqtANGm9gN5qPS3qAVtpBkz9KoLH3pFp1QiMhK5ASx4lKIZW06-ckxx9ZfjhfIdu7sqwy3pqtq6lWf11F2UsYAS8BDfIG8O-gAkiYG2jZSz7WNUMs?purpose=inline" alt="Ordnance Factories insignia" width="90" />

**Former Jr Works Manager (Group-B Gazetted, Ministry of Defence, Govt of India)**  
Former Government of India / Ordnance Factories professional  
**MCA (Cyber Security) — SRM-IST, Chennai (Pursuing)**

[![Portfolio](https://img.shields.io/badge/Professional_Portfolio-2027-7C3AED?style=for-the-badge)](https://naren-profile2027.netlify.app/) [![GitHub](https://img.shields.io/badge/GitHub-narenmrkp-24292F?style=for-the-badge&logo=github)](https://github.com/narenmrkp)

</div>

> Independent personal portfolio project. Former government service is biographical, not an endorsement. The historical emblem URLs are reused from the previously approved Project 88 README; their current availability has not been verified. Actual Google Colab execution on 10 December 2026 (IST): 46/46 tests passed, zero failures.

---
## 🟣 Executive summary & business requirements

DataTrust AI demonstrates a synthetic CRM lead pipeline for data engineering, marketing analytics and privacy-aware downstream processing. The prototype generates 5,000 base leads, deliberately injects 300 field defects and appends 100 duplicate rows. Seven validation rules quarantine unusable rows, direct identifiers are excluded, scoped contact patterns are redacted, HMAC tokens replace lead identifiers, and consent controls restrict the marketing dataset. SQLite computes regional/channel aggregates, while FastAPI and Gradio provide a testable interface.

| Requirement | Implemented solution |
|---|---|
| Reproducible synthetic data | Seeded NumPy and Faker; example.test domains; fictional contact range |
| Data quality | Seven field and uniqueness rules, minimized quarantine |
| PII detection | Email and formatted North American phone regex; labeled fixture |
| Pseudonymization | Ephemeral HMAC-SHA256, no key export |
| Purpose limitation | Consent-eligible feature dataset, excludes free text |
| Business analytics | SQLite SQL aggregation and reconciliation |
| API delivery | Five endpoints; demo key, validation and response tests |

## 🔵 System architecture

```mermaid
flowchart LR
 A[Synthetic CRM records] --> B[Quality gates]
 B -->|Invalid| Q[Quarantine reason codes]
 B -->|Valid| C[Exclude identifiers / redact notes]
 C --> D[Silver pseudonymous leads]
 D --> E[Consent filter]
 E --> F[Marketing features]
 F --> G[Gold SQL aggregates]
 G --> H[FastAPI / Gradio]
 classDef source fill:#fde68a,stroke:#d97706,color:#171717;
 classDef process fill:#ddd6fe,stroke:#7c3aed,color:#171717;
 classDef safe fill:#bbf7d0,stroke:#15803d,color:#171717;
 classDef bad fill:#fecaca,stroke:#dc2626,color:#171717;
 class A source;
 class B,C,D,E process;
 class F,G,H safe;
 class Q bad;
```

## 🟢 Actual Colab execution results

| Metric | Observed value |
|---|---:|
| Raw CRM rows | 5,100 |
| Accepted rows | 4,700 |
| Quarantined rows | 400 |
| Row quality pass rate | 92.16% |
| Consent-eligible marketing rows | 3,760 |
| Opted-out rows excluded | 940 |
| Email mentions redacted in accepted notes | 1,567 |
| Phone mentions redacted in accepted notes | 1,567 |
| Synthetic eligible lead value | 1,878,531.55 |
| Colab automated tests | 46/46 PASS |
| Gradio modules demonstrated | 6/6 |
| Pipeline elapsed time | 0.8163 seconds |

All monetary amounts and personal-looking data are synthetic. Tokens are pseudonymous rather than anonymous. The notebook produces a fresh ephemeral key on each run; token values are not stable across independent runs.

## 🟠 Data quality and privacy validation

| Rule | Failed rows |
|---|---:|
| Missing lead ID | 50 |
| Invalid email | 50 |
| Invalid phone | 50 |
| Unknown campaign | 50 |
| Invalid amount | 50 |
| Invalid consent value | 50 |
| Duplicate lead ID | 100 |

Defects are deliberately non-overlapping in this fixture. 5,100 = 4,700 + 400; 4,700 = 3,760 + 940. Quarantine records retain source row numbers and reasons, not the raw payload.

### 🧪 Scoped PII benchmark

40 labeled synthetic text cases; 40 true-positive mention counts, 0 false positives, 0 false negatives. Precision and recall are both 100% **only on this controlled fixture**. These results do not establish real-world PII detection accuracy. The prototype does not detect arbitrary names, addresses, national identifiers or all international phone formats. Structured name fields are removed by column policy rather than recognized by a general NER model.

## 🟡 Regional analytics & independent evidence reconciliation

| Region | Eligible leads | Synthetic value |
|---|---:|---:|
| East | 940 | 468,303.29 |
| North | 940 | 467,405.93 |
| South | 940 | 463,493.07 |
| West | 940 | 479,329.26 |
| **Total** | **3,760** | **1,878,531.55** |

The exported Silver data, consent-filtered feature dataset, quarantine reasons, redaction markers and all 16 Gold aggregates were independently reconciled. The fixture file contains counts, not span-level labels; the reported precision/recall is count-based on the controlled fixture. No hosted API rerun or real-world privacy audit is claimed. See [independent verification](evidence/independent_verification.json).

## 🟢 Privacy control matrix

| Control | Status | Evidence |
|---|---|---|
| Synthetic-only inputs | PASS | Faker names, reserved example.test domains, fictional phone range |
| Direct identifier exclusion | PASS | Column allowlist |
| Consent-based purpose filtering | PASS | YES-only marketing dataset |
| Pseudonymization | PASS | Ephemeral HMAC-SHA256; key not exported |
| Quarantine minimization | PASS | No raw payload in quarantine |
| Retention policy | DESIGN ONLY | Production expiry, deletion and scheduling not implemented |
| Production compliance | OUT OF SCOPE | No legal certification, IAM or external system audit |

## 🔐 REST API contract

| Method / route | Purpose |
|---|---|
| GET `/health` | Public demo health |
| GET `/summary` | Aggregate summary, regional filter |
| GET `/quality` | Rule-level metrics |
| GET `/marketing` | Regional aggregate rows and bounded limit |
| POST `/redact` | Scoped text redaction, synthetic text only |

Protected routes require a demo API key. Tests exercise HTTP 200, 401 and 422 outcomes, SQL parity and aggregate filtering. The in-process TestClient is not a production deployment.

## ✅ Complete automated test results

| Test | Status |
|---|---|
| Raw record count | PASS |
| Injected rule MISSING_ID | PASS |
| Injected rule INVALID_EMAIL | PASS |
| Injected rule INVALID_PHONE | PASS |
| Injected rule UNKNOWN_CAMPAIGN | PASS |
| Injected rule INVALID_AMOUNT | PASS |
| Injected rule INVALID_CONSENT | PASS |
| Injected rule DUPLICATE_ID | PASS |
| Quarantine count | PASS |
| Accepted count | PASS |
| Row accounting | PASS |
| Quarantine IDs unique | PASS |
| Pseudonym uniqueness | PASS |
| HMAC stable within run | PASS |
| HMAC separates identifiers | PASS |
| Direct identifier exclusion | PASS |
| No contact patterns in redacted notes | PASS |
| Nonnegative clean amounts | PASS |
| Campaign integrity | PASS |
| Consent values valid | PASS |
| Consent-based filtering | PASS |
| No opted-out tokens in marketing | PASS |
| Marketing excludes notes and consent | PASS |
| Quarantine has no raw payload | PASS |
| SQL count reconciliation | PASS |
| SQL value reconciliation | PASS |
| Detection fixture precision | PASS |
| Detection fixture recall | PASS |
| Detection negative case | PASS |
| Detection dual redaction | PASS |
| Policy controls pass | PASS |
| API Health | PASS |
| API Summary | PASS |
| API North | PASS |
| API Quality | PASS |
| API Marketing | PASS |
| API Missing key | PASS |
| API Invalid key | PASS |
| API Invalid region | PASS |
| API Invalid limit | PASS |
| API redaction | PASS |
| API redaction validation | PASS |
| API redaction auth | PASS |
| API summary parity | PASS |
| API regional aggregation | PASS |
| API aggregate filter/limit | PASS |

## 🖥️ Gradio modules

1. Data Quality Dashboard — rules and quarantine.
2. PII Detection & Redaction — synthetic text lab, labeled fixture metrics.
3. Privacy & Governance — consent and control matrix.
4. SQL Business Analytics — regional filtering, chart and aggregate tables.
5. REST API Lab — allowed and rejected requests.
6. Validation & Evidence — all tests, run summary, downloadable evidence.

## 📸 Actual Colab execution screenshots

### 01 · Data Quality Dashboard — seven rules and quarantine

![Data Quality Dashboard — seven rules and quarantine](screenshots/Project-90.1.png)

### 02 · PII Lab — combined email and phone redaction

![PII Lab — combined email and phone redaction](screenshots/Project-90.2.png)

### 03 · PII Lab — email-only redaction

![PII Lab — email-only redaction](screenshots/Project-90.3.png)

### 04 · PII Lab — phone-only redaction

![PII Lab — phone-only redaction](screenshots/Project-90.4.png)

### 05 · PII Lab — combined contact redaction

![PII Lab — combined contact redaction](screenshots/Project-90.5.png)

### 06 · PII Lab — clean text / negative test

![PII Lab — clean text / negative test](screenshots/Project-90.6.png)

### 07 · PII Lab — multiple email mentions

![PII Lab — multiple email mentions](screenshots/Project-90.7.png)

### 08 · Privacy & Governance — controls and pseudonymous records

![Privacy & Governance — controls and pseudonymous records](screenshots/Project-90.8.png)

### 09 · SQL Business Analytics — consent-filtered aggregates

![SQL Business Analytics — consent-filtered aggregates](screenshots/Project-90.9.png)

### 10 · REST API — authenticated summary / HTTP 200

![REST API — authenticated summary / HTTP 200](screenshots/Project-90.10.png)

### 11 · REST API — South marketing aggregates / HTTP 200

![REST API — South marketing aggregates / HTTP 200](screenshots/Project-90.11.png)

### 12 · REST API — invalid key / HTTP 401

![REST API — invalid key / HTTP 401](screenshots/Project-90.12.png)

### 13 · REST API — missing key / HTTP 401

![REST API — missing key / HTTP 401](screenshots/Project-90.13.png)

### 14 · Validation & Evidence — 46 tests and run summary

![Validation & Evidence — 46 tests and run summary](screenshots/Project-90.14.png)

[Standalone execution report](DataTrustAI_Execution_Report.html) · [All 46 tests](evidence/test_results.csv) · [API evidence](evidence/api_examples.json)

## 📁 Repository structure

```text
README.md
assets/DataTrustAI_Banner.svg
silver/redacted_leads.csv
silver/marketing_features.csv
gold/analytics.csv
gold/analytics.sql
evidence/quality_rules.csv
evidence/quarantine.csv
evidence/pii_fixture_results.csv
evidence/policy_controls.csv
evidence/test_results.csv
evidence/run_summary.json
evidence/api_examples.json
evidence/openapi.json
evidence/scope.txt
evidence/independent_verification.json
screenshots/Project-90.1.png ... Project-90.14.png
DataTrustAI_Execution_Report.html
```

## 🚀 Reproduction and source access

Use the original private single-cell Colab notebook on a CPU runtime. Install Faker, NumPy, Pandas, FastAPI, HTTPX, Matplotlib and Gradio. Run the cell and inspect the 46 automated tests and the six UI modules. A public Gradio demo should use only fictional input. The original `.ipynb` and `.py` files are retained privately and can be shared with recruiters upon request. This documentation package does not contain executable source.

## ⚠️ Scope, limitations and production roadmap

- This is a local synthetic data quality and privacy engineering prototype, not a certified compliance system.
- No real CRM data, production identity provider, cloud deployment, Databricks execution, Presidio or Great Expectations integration is claimed.
- Regex coverage is narrow and deliberately transparent; structured name exclusion and HMAC do not guarantee anonymization.
- Retention/deletion policy is design-only; no automated expiry or legal compliance audit is implemented.
- The public demo key provides an authentication demonstration only. Do not submit actual personal data or confidential information.
- Future work: configurable quality contracts, multilingual PII recognition, managed secrets, production access control, audit retention and independent privacy evaluation.

---
<div align="center">

![Data Engineering](https://img.shields.io/badge/Data_Engineering-92_Project_Portfolio-7C3AED?style=for-the-badge) ![Validation](https://img.shields.io/badge/Colab_Validation-46_PASS-16A34A?style=for-the-badge)

**Narendra Nandyala · Enterprise AI & Data Engineering Portfolio**

</div>
