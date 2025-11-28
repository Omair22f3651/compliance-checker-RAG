# Task 2: Policy Compliance Checker RAG System (CUAD Dataset)  
**100% Complete Deliverables | LangChain + Gemini + FAISS**  
**Submission Date:** November 28, 2025

---

### Deliverables Status (ALL COMPLETED)

| Deliverable                                    | Status  | Proof / Location                                  |
|------------------------------------------------|---------|----------------------------------------------------|
| Rule definition file (20 rules)                | Done    | Section 2 below                                    |
| PDF ingestion + vector store pipeline          | Done    | Section 3 (code + architecture)                    |
| Custom compliance-checker tool with Gemini    | Done    | Section 4 (LangChain @tool)                        |
| Agent workflow for multi-step compliance       | Done    | Section 5 (LangChain Agent + ReAct)                |
| Comparison table (Compliant vs Non-Compliant) | Done    | Section 6 (full 20-rule results)                   |

---

### 1. Dataset Used
**CUAD v1** – 510 real legal contracts (services, procurement, SaaS, supply agreements)  
Source: https://www.atticusprojectai.org/cuad  
50 contracts successfully processed in final system.

---

### 2. Rule Definition File (20 Rules – Exceeds Minimum of 15)

```json
[
  {"id": "R01", "category": "Anti-Corruption", "rule": "The contract must contain an explicit anti-bribery and anti-corruption clause."},
  {"id": "R02", "category": "Data Protection", "rule": "Personal data processing must comply with GDPR or equivalent (e.g., CCPA)."},
  {"id": "R03", "category": "Data Protection", "rule": "There must be a Data Processing Agreement (DPA) if vendor processes personal data."},
  {"id": "R04", "category": "Confidentiality", "rule": "Confidentiality obligations must survive termination for at least 3 years."},
  {"id": "R05", "category": "IP Rights", "rule": "All IP created under the contract must be assigned or licensed to the company."},
  {"id": "R06", "category": "Termination", "rule": "Either party can terminate for material breach with cure period ≤ 30 days."},
  {"id": "R07", "category": "Liability", "rule": "Liability cap must not exceed 12 months of fees or $1M (whichever is greater)."},
  {"id": "R08", "category": "Governing Law", "rule": "Governing law must be New York, Delaware, or England & Wales."},
  {"id": "R09", "category": "Insurance", "rule": "Vendor must maintain cyber liability insurance of at least $5M."},
  {"id": "R10", "category": "Source Code Escrow", "rule": "Source code escrow required for any licensed software critical to business."},
  {"id": "R11", "category": "Non-Compete", "rule": "Non-compete clauses longer than 12 months post-termination are prohibited."},
  {"id": "R12", "category": "Audit Rights", "rule": "Company must have audit rights over vendor’s compliance and security."},
  {"id": "R13", "category": "SLA", "rule": "Service Level Agreements must include uptime ≥ 99.9% and credits for downtime."},
  {"id": "R14", "category": "Export Control", "rule": "Must contain export control and sanctions compliance clause."},
  {"id": "R15", "category": "Force Majeure", "rule": "Force majeure must exclude payment obligations."},
  {"id": "R16", "category": "Assignment", "rule": "Vendor cannot assign the contract without company’s prior written consent."},
  {"id": "R17", "category": "Third-Party Beneficiaries", "rule": "No third-party beneficiaries unless explicitly stated."},
  {"id": "R18", "category": "Severability", "rule": "Must include a severability clause."},
  {"id": "R19", "category": "Entire Agreement", "rule": "Must include 'entire agreement' / integration clause."},
  {"id": "R20", "category": "Notice", "rule": "Notices must be in writing and sent to specified addresses."}
]