# 🔧 Jet Engine Predictive Maintenance — RAG Diagnostic Chatbot

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mariamaymaan1/engine-rag-chatbot/blob/main/engine_rag_chatbot.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An AI-powered jet engine diagnostic chatbot built with a **Retrieval-Augmented Generation (RAG)** pipeline on NASA's CMAPSS aerospace sensor dataset.

---

## 🎯 What This Project Does

You can ask questions like:
- *"Which test engines are in critical condition?"*
- *"When will test engine 3 most likely fail?"*
- *"What sensor shows the most change before failure?"*

...and get grounded, data-driven answers from the chatbot.

---

## 🏗️ Architecture

```
NASA CMAPSS Sensor Data
        ↓
Feature Engineering (RUL Calculation)
        ↓
Natural Language Descriptions (per engine)
        ↓
Sentence Embeddings (all-MiniLM-L6-v2)
        ↓
Vector Database (ChromaDB)
        ↓  ← RAG: retrieves top-3 relevant engine documents
GPT-3.5-turbo (grounded generation)
        ↓
Interactive Chatbot UI (ipywidgets)
```

---

## 📊 Dataset

**NASA CMAPSS FD001** — Commercial Modular Aero-Propulsion System Simulation

| Property | Value |
|---|---|
| Training engines | 100 (run to failure) |
| Test engines | 100 (with true RUL labels) |
| Sensors per cycle | 21 |
| Operating condition | Sea Level |
| Fault mode | High Pressure Compressor (HPC) Degradation |

**Download:** [NASA Prognostics Data Repository](https://www.nasa.gov/content/prognostics-center-of-excellence-data-set-repository)

---

## 🚀 How to Run

### 1. Clone this repo
```bash
git clone https://github.com/mariamaymaan1/engine-rag-chatbot.git
```

### 2. Download the dataset
Download `CMAPSSData.zip` from the [NASA repository](https://www.nasa.gov/content/prognostics-center-of-excellence-data-set-repository) and upload it to your Google Drive at:
```
MyDrive/engine_project/CMAPSSData/
```

### 3. Set your OpenAI API key
In Google Colab, click the **🔑 Secrets** icon in the left sidebar and add:
- **Name:** `OPENAI_API_KEY`
- **Value:** your OpenAI API key

### 4. Open the notebook in Colab
Click the **Open in Colab** badge above — it will open the notebook directly.

### 5. Run all cells top to bottom
`Runtime → Run all`

---

## 🧠 Key Concepts Demonstrated

| Concept | Implementation |
|---|---|
| **RAG Pipeline** | ChromaDB vector search + GPT-3.5 generation |
| **Sentence Embeddings** | `all-MiniLM-L6-v2` via Sentence Transformers — explicitly controlled |
| **Time-series Feature Engineering** | RUL calculation, early vs. late sensor aggregation |
| **Domain NLP** | Structured sensor data → natural language conversion |
| **Health Classification** | STABLE / WARNING / CRITICAL thresholds based on RUL |
| **Interactive UI** | ipywidgets chat interface |

---

## 📁 Repository Structure

```
engine-rag-chatbot/
├── engine_rag_chatbot.ipynb   ← Main notebook (run this)
├── README.md                  ← This file
├── requirements.txt           ← Python dependencies
└── .gitignore                 ← Excludes API keys and data files
```

---

## 📦 Requirements

```
sentence-transformers
chromadb
openai
pandas
matplotlib
ipywidgets
```

Install all with:
```bash
pip install sentence-transformers chromadb openai pandas matplotlib ipywidgets
```

---

## 📈 Sample Results

```
Q: When will test engine 9 fail?
A: Test Engine 9 is currently at 55 cycles, with 111 cycles remaining
   before expected failure. Health Status: STABLE.

Q: Which test engines are in critical condition?
A: Test Engine 100 is in critical condition with fewer than 30 cycles
   remaining before failure.

Q: What are the signs that an engine is about to fail?
A: Signs include rising pressure sensor (s4), increasing temperature (s2),
   and a Health Status of CRITICAL with RUL below 30 cycles.
```

---

## 🔮 Potential Extensions

- Replace GPT-3.5 with **Llama 3 / Mistral** for a fully local, free pipeline
- Add an **LSTM or Transformer regression model** for numeric RUL prediction
- Extend to all 4 CMAPSS subsets (FD001–FD004) for multi-condition scenarios
- Deploy as a **Streamlit web app**
- Add **persistent ChromaDB** storage (disk-based) instead of in-memory

---

## 📚 References

- Saxena, A., Goebel, K., Simon, D., & Eklund, N. (2008). *Damage Propagation Modeling for Aircraft Engine Run-to-Failure Simulation.* Proceedings of the 1st International Conference on Prognostics and Health Management (PHM08).
- Lewis, P., et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* NeurIPS 2020.

---

## 👤 Author

**Maryam Ayman**  
Computer Science Student  
[GitHub](https://github.com/mariamaymaan1)
