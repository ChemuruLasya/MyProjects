# AI and Data Projects Portfolio

Production-minded projects across Generative AI, financial risk analytics and big data, built with Python, LLMs, LangGraph and PySpark.

| Project | What it does | Stack |
|---|---|---|
| [GenAI Transaction Extraction Platform](#1-genai-transaction-extraction-platform) | Extracts transactions from billing documents into structured JSON and Excel reports | LangGraph, LLMs, custom OCR, Python |
| [Credit Loss Estimation and Forecasting](#2-credit-loss-estimation-and-forecasting) | Estimates and forecasts credit losses for a credit card portfolio | PySpark, Python, SQL, Tableau |

---

## 1. GenAI Transaction Extraction Platform

An end-to-end GenAI application that replaced manual data entry of billing-document transactions for an enterprise client.

### The problem

Operators were manually keying in roughly **22,000 transactions per day** from billing documents. The work was slow, repetitive and error-prone, and the documents arrived in a huge variety of layouts.

### The solution

The application reads every page of a document, extracts each transaction into a structured JSON record, applies the required calculations and writes the results to Excel.

### Results

| Metric | Outcome |
|---|---|
| Volume handled | ~22,000 transactions per day |
| Time and effort | Reduced by **75%** |
| Extraction accuracy | ~**95%** |
| Document formats supported | **1,500+** |

### How it works

```
Document intake -> OCR -> Text restructuring -> LLM extraction -> Cleaning -> Calculations -> Excel output
```

1. **Document intake:** accepts multi-page billing documents.
2. **Custom OCR:** extracts page text and reorganizes it into a layout the LLM can read reliably.
3. **LangGraph workflow:** routes each page through the right multi-step path for its document format.
4. **LLM extraction:** carefully tuned prompts pull every transaction on a page into a defined JSON schema.
5. **Cleaning and validation:** normalizes fields and formats, and checks outputs before use.
6. **Processing:** runs the accounting and math operations.
7. **Excel generation:** produces the final formatted workbook.

### Tech stack

Python, LangGraph, LLMs (Azure OpenAI GPT), custom OCR, prompt engineering, Pandas, Excel automation.

### Note

This was built for a client. The source code, sample documents and data are confidential and are not included in this repository. This section describes the approach and outcomes only.

---

## 2. Credit Loss Estimation and Forecasting

Financial risk analytics pipeline built during my internship at Synchrony Financial. It estimates credit losses for a credit card portfolio and projects them into future periods.

### Pipeline

```
Historical financial data -> PySpark preprocessing -> Historical loss calculation -> Forecasting -> Tableau risk dashboards
```

### My contributions

- Optimized the Python credit loss model by removing unused models and replacing hard-coded parameters with configurable inputs, making it easier to maintain and extend.
- Converted development notebooks into production Python scripts and versioned them in Bitbucket.
- Wrote a shell script that automates Spark configuration, runs the scripts and handles input errors.
- Customized Tableau dashboards for quick risk insights, and built SQL test datasets for validation.

### Results

| Metric | Outcome |
|---|---|
| Model execution time | Reduced by **25%** |
| Deployment | Model moved to **operational mode** |

### Tech stack

Python, PySpark, SQL, Tableau, Bitbucket, Shell scripting.

### Note

This was an internal project at a financial institution. Code and data are confidential and are not included in this repository.

---

## About me

AI Engineer building end-to-end GenAI applications with Python, LLMs, RAG and LangGraph. Open to AI Engineer, ML Engineer and Data Scientist roles.

- LinkedIn: <https://www.linkedin.com/in/chemurulasya/>
- Email: <lasya.engineer@gmail.com>
