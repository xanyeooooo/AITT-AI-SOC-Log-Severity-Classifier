# AI-Powered Security Log Severity Classification  
**Machine Learning for SOC Alert Prioritisation**

> ⚠️ **Disclaimer**  
> This project was conducted for academic purposes in a controlled environment.  
> The dataset used (UNSW-NB15) is a publicly available cybersecurity dataset.  
> No real production systems or live security infrastructure were involved.

---

## 📘 Project Overview

Security Operations Centers (SOCs) process thousands of security logs daily.  
Manual triage creates alert fatigue, delayed detection, and risk of overlooking critical threats.

This project develops a **machine learning-based severity classification system** that:

- Accepts **raw, unstructured log text**
- Automatically classifies alerts into:
  - Critical
  - High
  - Medium
  - Low
- Processes logs within **30 seconds**
- Reduces false positives and analyst workload

The system demonstrates how AI can assist SOC teams by transforming raw logs into prioritised, actionable intelligence :contentReference[oaicite:0]{index=0}.

---

## 🎯 Objectives

- Build a text-based severity classifier using raw log inputs only
- Achieve ≥85% classification accuracy (achieved 82%)
- Maintain ≥75% recall for critical alerts (achieved 78%)
- Complete end-to-end processing within 30 seconds
- Simulate realistic messy SOC log conditions

---

## 📂 Dataset

### UNSW-NB15 Dataset

- 175,341 records (training subset used)
- 45 network flow features
- 10 classes (Normal + 9 attack types)
- Publicly generated via UNSW Canberra Cyber Range Lab
- Hybrid of real normal traffic and synthetic attacks

Attack categories include:

- Exploits
- DoS
- Reconnaissance
- Backdoor
- Shellcode
- Worms
- Fuzzers
- Generic
- Analysis

Original dataset source:  
Moustafa & Slay, UNSW-NB15 Dataset :contentReference[oaicite:1]{index=1}

---

## 🔄 Priority Mapping Strategy

Attack categories were transformed into four operational severity levels:

| Attack Category Example | Priority |
|--------------------------|----------|
| DoS, Worms               | Critical |
| Exploits, Shellcode      | High     |
| Reconnaissance, Analysis | Medium   |
| Normal, Generic          | Low      |

Final distribution:
- Low: 65%
- High: 20%
- Medium: 7%
- Critical: 7%

This mirrors real SOC alert distributions.

---

## 🧠 Feature Engineering Approach

### 1️⃣ Raw Log Construction

Structured network features were transformed into synthetic raw logs.

Example:
proto=tcp service=http dur=0.45 spkts=12 dpkts=10 sbytes=1300 dbytes=980 state=ESTABLISHED

To simulate real SOC conditions:
- Random field removal
- Segment reordering
- Irregular spacing
- Formatting inconsistencies

This forced the model to learn **textual patterns**, not structured column positions.

Final dataset:
raw_log | priority

---

## 🤖 Machine Learning Pipeline

### Text Vectorisation
- TF-IDF
- Unigrams + Bigrams
- min_df=5
- Max 50,000 features

### Model
- Logistic Regression
- `class_weight="balanced"` to mitigate class imbalance

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

---

## 📊 Model Performance

| Metric | Result |
|--------|--------|
| Accuracy | 82% |
| Weighted F1-score | 83% |
| Critical Recall | 78% |
| Low Recall | 94% |

### Observations

- Model demonstrates **risk-averse behaviour**
- Frequently escalates ambiguous logs to "Critical"
- High recall for severe alerts
- Trade-off: increased false positives

This prioritises **threat detection over under-classification**, aligned with SOC defensive principles.

---

## 🔍 Key Analysis Performed

- Data quality assessment (no missing values, no duplicates)
- Correlation analysis
- Feature variance selection
- Kruskal-Wallis statistical testing
- Protocol risk profiling
- Temporal feature analysis (30-second processing feasibility)
- PCA separability assessment
- Class imbalance evaluation

---

## 🛠️ Technical Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

---

## 🧠 Key Learning Outcomes

- Converting structured network flows into realistic raw logs
- Handling class imbalance in multi-class classification
- Designing security-focused evaluation metrics
- Understanding recall vs precision trade-offs in SOC environments
- Applying NLP techniques to cybersecurity problems
- Building ML systems under operational constraints (30-second SLA)

---

## 📈 Operational Impact

Without automation:
- SOCs receive 10,000+ alerts daily
- ~95% are false positives
- MTTD: 4–6 hours

With automated classification:
- Detection within 30 seconds
- Reduced analyst workload
- Faster escalation of critical threats
- Structured, scalable prioritisation workflow

---
