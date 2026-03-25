# 🚀 HEPSIM — Agentic Lagrangian Extraction

**GSoC 2026 Proposal — ML4SCI**  
Author: Kunal Likhitkar  

---

## 📌 Overview
This project aims to automate the conversion of BSM Lagrangians from research papers into executable **FeynRules (.fr)** models using an **agentic AI pipeline** integrated with HEPTAPOD.

> 📄 Paper → 🧠 Extraction → ⚙️ Generation → ✅ Validation → 📦 UFO Model

---

## 🧠 Approach
- **Extraction Agent** — RAG-based retrieval (SciBERT + FAISS)  
- **Generation Agent** — Structured JSON → `.fr` conversion  
- **Validation Agent** — Gauge invariance & consistency checks  
- **Audit Trail** — Fully reproducible pipeline  

---

## 🛠️ Tech Stack
- LangGraph / LangChain  
- SciBERT + FAISS  
- GPT-4o / Llama-3 (fallback)  
- Regex + Pydantic (structured parsing)  
- FeynRules + HEPTAPOD  

---

## ⚠️ Reliability Design
- Schema validation (anti-hallucination)  
- Regex fallback parsing  
- Self-correction loop (≤3 retries)  
- Cross-paper consensus for ambiguity  

---

## 📊 Evaluation Task (HEPSIM)

Implemented full pipeline for **Quark vs Gluon Jet Classification**:

- Model: Random Forest  
- AUC: **0.858**  
- Key Features:
  - Multiplicity  
  - Energy Dispersion  
  - Mean Momentum  

📌 Insight:  
Rest-frame features improve physical interpretability but slightly reduce predictive performance (~2–4% AUC drop).

---

## ⚙️ How to Run the Evaluation Notebook
To keep the repository lightweight, the 100MB+ dataset is not included. To run `evaluation_task.ipynb` locally:

1. Clone this repository.
2. Download the Pythia8 Quark and Gluon Jets dataset (specifically `QG_jets.npz`) from [Zenodo](https://zenodo.org/records/3164691).
   ```bash
   wget "[https://zenodo.org/api/records/3164691/files/QG_jets.npz/content](https://zenodo.org/api/records/3164691/files/QG_jets.npz/content)" -O QG_jets.npz
3. Place QG_jets.npz in the root directory alongside the notebook.
4. Run the Jupyter Notebook.

---

## 📂 Repository Contents
- `evaluation_task.ipynb` → Complete HEPSIM evaluation  
- `README.md` → Project overview  

---

## 📬 Contact
Email: kunallikhitkar31@gmail.com  
