# RITEK_REPORT


# Knowledge Graph for Medical Document Retrieval & Question Answering (RITEK Benchmark)

**Student Name:** Bùi Duy Thắng  
**Student ID:** `25022017`  
**Research Track:** Track 1 — Knowledge Graph for Medical Document Retrieval (Prime Subset)  
**Benchmark Dataset:** [RITEK: Medical-Textual-KG-Reasoning-Benchmark](https://github.com/ToneLi/Medical-Textual-KG-Reasoning-Benchmark)

---

## 1. Repository Structure

This repository contains the complete implementation, exploratory data analysis, experimental configurations, and final LaTeX-compiled research report:

```text
├── README.md                                  # Experimental setup, environment details, and execution guide
├── ReportRitek_BuiDuyThang_25022017.pdf       # Final research report (compiled via LaTeX)
├── Task1_eda_prime.ipynb                      # Task 1: Exploratory Data Analysis & visualization on the Prime subset
├── Task2a_Subgraph_retrieval.ipynb            # Task 2a: Subgraph retrieval pipeline & evaluation (F2, Hit@1, Recall@20)
└── Task2b_KGQA.ipynb                          # Task 2b: Knowledge Graph Question Answering & evaluation (EM PRF, ROUGE PRF)
```
## 2. Dataset Overview (PrimeKG Subset)
 - Detailed in RITEK data subset link

## 3. Models & Parameter Budget Compliance (< 7B Parameters)

All models utilized across both Subgraph Retrieval and KGQA pipelines are **open-weight**, and the **combined total parameter count is ~3.22B** (strictly under the **7B** parameter limit):

| Pipeline Stage | Notebook | Model Architecture | Role | Parameter Count |
| :--- | :--- | :--- | :--- | :---: |
| **Subgraph Retrieval (Bi-Encoder)** | `Task2a_Subgraph_retrieval.ipynb` | **SapBERT** (`cambridgeltl/SapBERT-from-PubMedBERT-fulltext`) | Entity linking & dense semantic scoring | ~0.11B |
| **Subgraph Retrieval (Reranker)** | `Task2a_Subgraph_retrieval.ipynb` | **MedCPT-Cross-Encoder** (`ncbi/MedCPT-Cross-Encoder`) | Domain-specific medical triple reranking | ~0.11B |
| **KG Question Answering** | `Task2b_KGQA.ipynb` | **Qwen2.5-3B-Instruct** + **QLoRA Adapters** ($r=16, \alpha=32$) | Multi-hop subgraph reasoning & answer synthesis | ~3.00B |
| **Total Parameter Budget** | — | — | **Combined Total (< 7B Limit)** | **~3.22B** |

## 4. Environment & Dependencies

### 4.1. Execution Environment
* **Platform:** GPU-accelerated Python environment (Google Collab with GPU T4)

## 5. Step-by-Step Execution Guide

1. **Prepare the RITEK PrimeKG Dataset:**  
   Download the `Prime` subset files (`prime_KG.txt`, `node_info.pkl`, `node_type_dict.pkl`, `edge_type_dict.pkl`, and QA train/test splits) from the official [RITEK GitHub repository](https://github.com/ToneLi/Medical-Textual-KG-Reasoning-Benchmark).
2. **Update Directory Paths:**  
   Open each notebook and update the data/output directory variables in the initial configuration cell to match your local or Google Drive path.
3. **Run Task 1 (`Task1_eda_prime.ipynb`):**  
   Execute all cells sequentially to reproduce graph scale statistics, degree distributions, token length analyses, and multi-hop answer coverage plots.
4. **Run Task 2a (`Task2a_Subgraph_retrieval.ipynb`):**  
   Execute all cells to run the Hybrid + PPR + MedCPT-Cross-Encoder retrieval pipeline, compute $F_2$, $\text{Hit@1}$, and $\text{Recall@20}$, and save the retrieved top-20 subgraphs.
5. **Run Task 2b (`Task2b_KGQA.ipynb`):**  
   Load the retrieved subgraphs from Task 2a, run QLoRA fine-tuning and deterministic inference with `Qwen2.5-3B-Instruct`, and evaluate **Exact Match (Precision, Recall, F1)** and **ROUGE (Precision, Recall, F1)**.