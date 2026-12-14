<div align="center">

# Yi Zhao (Evan)

**M.S. in Computer Science @ USC (Los Angeles, CA)** · **Ex-MLE Intern @ SHEIN** · **Ex-Research Assistant @ Boston College**  
Building high-reliability **LLM & Agent Infrastructure**, **Distributed Backend Services**, and **Multimodal / Retrieval ML Systems**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Yi_Zhao-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yi-z-95851b361/)
[![Kaggle](https://img.shields.io/badge/Kaggle-Competitions_Expert_(2x_Bronze)-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/zynewbie)
[![Email](https://img.shields.io/badge/Email-yzhao470@usc.edu-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:yzhao470@usc.edu)
[![Location](https://img.shields.io/badge/Location-Los_Angeles,_CA-111827?style=flat-square)](https://github.com/createrW)

</div>

---

### Experience & Research Highlights

- **SHEIN — Machine Learning Engineer Intern** *(Trust & Safety R&D)*: Architected DAG-based multi-agent prompt optimization & evaluation services adopted by 120+ MLEs/analysts (3d → 4h turnaround; recall 76.6% → 97.4%), and incremental multimodal retrieval pipelines over **1.4B vectors** (Kafka + Milvus/DiskANN + Qwen3-VL).
- **Boston College — Research Assistant** *(Computer Vision Lab)*: Built PB-scale 3D electron microscopy volumetric pipelines (`h5py`, `CloudVolume`) and Graph Attention Network / VLM error-correction models (**87.99% F1**, +8.58 pts over nnU-Net; 3,633 3D cases repaired in 85.2 min on 1× A800).
- **Publications**:
  - [*NuGraph: Graph-Based Reasoning over 3D Primitives for Nucleus Segmentation Correction*](https://www.biorxiv.org/content/10.64898/2026.05.16.725603v1) — **bioRxiv**, 2026.
  - [*Two-Stage Adaptive Network for Semi-Supervised Cross-Domain Crater Detection under Varying Scenario Distributions*](https://www.mdpi.com/2072-4292/16/11/2024) — **Remote Sensing**, 2024, 16(11), 2024.

---

### Featured Engineering & ML Systems

| System | Stack | Verified Engineering & Evaluation Highlights |
|---|---|---|
| **[jev-routing](https://github.com/createrW/jev-routing)** | `Go` `PostgreSQL` `Redis Lua` `SQLite` `SSE` `k6` | OpenAI-compatible multi-tenant LLM cost-control gateway: **57.8% cost reduction** at 88.1% accuracy; reserve-then-settle ledger with **zero drift across 1.24M k6 reservations** and `kill -9` crash recovery. |
| **[enterprise-knowledge-assistant](https://github.com/createrW/enterprise-knowledge-assistant)** | `Node.js` `React` `LanceDB` `MCP` `Docker` | Department-scoped RAG & SHA-256 URL-bound MCP gateway ([Live Demo](https://kb.kskb1.me)); passed 24/24 cross-department RBAC probes and cut 10-RPS saturation p50 TTFT overhead from **5.0s → 67ms**. |
| **[qiyegd_platform](https://github.com/createrW/qiyegd_platform)** | `TypeScript` `NestJS` `Vue 3` `MySQL` `Bull/Redis` | Self-service cloud VM approval & async provisioning platform with idempotency keys, DB-clock CAS leases (exactly-once across `kill -9` crashes), and bounded Redis outage recovery (23s → ~4s row-lock hold). |
| **[shopsage-recommender](https://github.com/createrW/shopsage-recommender)** | `PyTorch` `LightGBM` `Milvus Lite` `BM25` | Reproducible two-stage recommender on MovieLens-20M under strict strong-generalization split: **0.5420 Recall@50** (+0.021 over EASE baseline) at **8.6 ms p95** CPU serving latency. |
| **[llm-eval-harness](https://github.com/createrW/llm-eval-harness)** | `Python` `Transformers` `Modal A10` | Statistical LLM benchmark suite (HellaSwag, GSM8K) featuring seeded bootstrap 95% CIs, paired multiplicity-corrected hypothesis tests, ANOVA variance split, and 100% deterministic local reruns. |
| **[3D-electron-microscopy-segmentation](https://github.com/createrW/3D-electron-microscopy-segmentation)** | `PyTorch` `3D U-Net` `DenseUNet-3D` `Boundary DoU` | Volumetric mitochondria segmentation on EPFL CA1 hippocampus 3D EM stacks: custom 3D U-Net & 3D-DenseUNet-569 with Boundary DoU loss (**+14.0 IoU pts** over Dice loss, outperforming 2D ResNeSt-200e baselines). |

---

### Core Stack

- **Languages**: `Python` · `Go` · `Java` · `TypeScript` · `C++` · `SQL (PostgreSQL / MySQL)`
- **LLM, Multimodal & RecSys**: `PyTorch` · `vLLM` · `Hugging Face Transformers` · `verl / GRPO / DPO` · `LightGBM` · `Milvus (DiskANN)` · `LanceDB` · `FAISS` · `MCP`
- **Distributed Systems & Infra**: `Spring Boot` · `NestJS` · `Node.js` · `Kafka` · `Redis (Lua / Bull)` · `Iceberg / S3` · `Docker` · `Kubernetes` · `OpenTelemetry` · `k6`
