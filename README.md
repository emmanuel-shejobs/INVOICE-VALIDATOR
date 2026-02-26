# 🚀 AI-Powered Contract Intelligence & Invoice Validation System

An end-to-end AI-driven system that automates **contract rule extraction**, **invoice calculation**, and **invoice validation** using Large Language Models (LLMs) and structured rule engines.

Built during my 3-month AI Internship at **She-Jobs Tech** to solve real-world financial automation challenges.

---

## 📌 Project Overview

This project eliminates manual contract interpretation and invoice validation by combining:

* 📄 PDF contract parsing
* 🧠 LLM-powered structured data extraction
* 📊 YAML-based rule engine
* 💰 Automated invoice computation
* 🔍 Intelligent invoice mismatch detection
* 🌐 Interactive Streamlit dashboard

The system converts unstructured contract documents into structured billing rules and automatically validates invoices against them.

---

## 🎯 Business Problem

Organizations often struggle with:

* Manual extraction of billing rules from contract PDFs
* Time-consuming invoice validation processes
* High risk of calculation inconsistencies
* Limited transparency in financial discrepancy detection

Manual validation is:

* Slow
* Error-prone
* Non-scalable

This system was built to automate and standardize this process.

---

## 🧠 Solution Architecture

```
Contract PDF
     ↓
PDF Text Extraction (pdfplumber)
     ↓
LLM Processing (Meta-Llama / GPT via API)
     ↓
Structured YAML Rule Generation
     ↓
Invoice Calculation Engine
     ↓
Client Invoice Comparison
     ↓
Automated Mismatch Report (HTML + Markdown)
```

---

## 🛠 Tech Stack

| Layer             | Technology                             |
| ----------------- | -------------------------------------- |
| Frontend          | Streamlit                              |
| Backend           | Python                                 |
| AI Model          | Meta-Llama 3 (via LM Studio) / GPT API |
| Data Format       | YAML / JSON                            |
| PDF Processing    | pdfplumber                             |
| Rule Engine       | Custom Python Logic                    |
| Validation Engine | Matching + Fuzzy Logic                 |
| Reporting         | HTML + Markdown generation             |

---

## 📂 Project Structure

```
project-root/
│
├── app.py                         # Streamlit dashboard
├── generate_contract_output.py    # LLM-based rule extraction
├── calculate_invoice.py           # Invoice calculation engine
├── compare_invoices.py            # Validation & report engine
├── data/
│   ├── sample_contract.pdf
│   ├── sample_timesheet.json
│   ├── sample_client_invoice.json
│
└── requirements.txt
```

---

## 🔎 Core Modules

### 1️⃣ Contract Rule Extraction Engine

* Extracts text from PDF contracts
* Uses structured prompt engineering
* Enforces strict YAML output
* Validates YAML format before processing
* Handles API errors and malformed responses

**Key Features:**

* Deterministic LLM output (low temperature)
* Strict formatting guardrails
* Numeric normalization (no %, no currency symbols)
* Structured billing schema enforcement

---

### 2️⃣ Invoice Calculation Engine

Applies extracted YAML rules dynamically to shipment data.

Handles:

* Base freight
* High value surcharge
* Commodity surcharge
* Fuel surcharge (FSC)
* GST
* Insurance
* Peak season surcharge
* Failed delivery penalties
* Loading/unloading charges

Produces structured invoice JSON.

---

### 3️⃣ Invoice Validation Engine

Compares system-generated invoice with client invoice.

Matching strategies include:

* Exact description match
* Known terminology mapping
* Substring matching
* Token-overlap similarity logic

Generates:

* 📄 Markdown mismatch report
* 🌐 Professional HTML validation dashboard

---

## 📊 Business Impact

| Metric                   | Before               | After               |
| ------------------------ | -------------------- | ------------------- |
| Contract rule extraction | Manual               | Automated           |
| Invoice validation time  | Several hours        | Minutes             |
| Error detection          | Manual review        | Automated detection |
| Report generation        | Manual documentation | Instant HTML output |

This solution significantly improves operational efficiency and reduces billing risk.

---

## 💡 AI Engineering Highlights

* Applied prompt engineering best practices
* Implemented hallucination control mechanisms
* Built deterministic structured output enforcement
* Integrated local LLM deployment (LM Studio)
* Designed system to avoid heavy GPU dependencies
* Resolved DLL and torch compatibility issues
* Designed scalable modular architecture

---

## 🔐 Reliability & Engineering Practices

* Modular code separation
* Defensive programming
* YAML schema validation
* Structured exception handling
* Reproducible output format
* UI-driven workflow management
* Clean session state handling in Streamlit

---

## 🧪 Testing Approach

* Unit testing per module
* Real contract validation tests
* Edge case simulation
* Invalid YAML handling
* API failure simulation
* Windows compatibility testing

---

## 🚀 How to Run

### 1️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 2️⃣ Start LM Studio (if using local LLM)

* Load Meta-Llama-3-8B-Instruct
* Enable OpenAI-compatible API
* Confirm endpoint:

```
http://localhost:1234/v1/chat/completions
```

### 3️⃣ Launch Streamlit App

```bash
python -m streamlit run app.py
```

---

## 🖥 Application Workflow

### Tab 1 — Contract Extraction

* Upload PDF
* Extract structured YAML rules
* Edit or download YAML

### Tab 2 — Invoice Calculation

* Upload shipment timesheet JSON
* Generate invoice automatically

### Tab 3 — Validation

* Upload client invoice
* Generate automated mismatch report

---

## 🧩 Challenges Overcome

* PyTorch DLL initialization errors
* LM Studio API payload misconfiguration
* Invalid YAML output from LLM
* Cross-module import path errors
* Model compatibility issues
* Windows environment constraints

Each challenge was resolved through systematic debugging and refactoring.

---

## 📈 Scalability Potential

Future enhancements include:

* Multi-contract management system
* Contract version control
* Cloud deployment
* Database-backed rule storage
* Role-based authentication
* RAG-enhanced contract understanding
* Enterprise API monetization

---

## 🏆 What This Project Demonstrates

✔ LLM system integration
✔ Prompt engineering expertise
✔ Business-aligned AI solutions
✔ Structured data transformation
✔ Real-world financial automation
✔ Debugging under production constraints
✔ System architecture thinking
✔ End-to-end product delivery

---

## 👨‍💻 Author

Emmanuel (AI Intern) as part of a 3-month AI Internship at **She-Jobs Tech**.

This project reflects hands-on experience in:

* AI system design
* Financial automation
* Backend engineering
* Model integration
* Business-driven development


# SCREENSHOTS

<img width="650" height="434" alt="image" src="https://github.com/user-attachments/assets/444f56ce-0e47-45c8-991e-dc0ce1b62d20" />

## INITIAL DEVELOPMENT

<img width="1920" height="1128" alt="image" src="https://github.com/user-attachments/assets/57ddaba8-63aa-4f7d-ac90-7232db5517a1" />

<img width="1920" height="1128" alt="image" src="https://github.com/user-attachments/assets/26ffdd2a-c2b4-4099-abc3-31c3d1737d6f" />


