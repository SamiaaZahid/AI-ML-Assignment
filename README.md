# AI-101 Machine Learning Assignment (70177711)

![License: MIT](https://img.shields.io/badge/License-MIT-1f6feb?style=flat-square) ![Language: Python](https://img.shields.io/badge/Language-Python-3776ab?style=flat-square)

- **Student Name:** Samia Zahid
- **SAP ID:** 70177711
- **Program:** BS Robotics and AI — Section C
- **Course:** Introduction to Artificial Intelligence (AI-101) — Fall 2026

## Completed Tasks Across All Pools

| Pool | Task ID & Title | Folder | Notebook | Report PDF | Best Model & Test Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pool A** | **A1:** Tabular Classification & Baseline Modeling | `A1_Task/` | `A1_notebook.ipynb` | `70177711_A1_Report.pdf` | Completed & Verified |
| **Pool A** | **A2:** Supervised Learning & Feature Engineering | `A2_Task/` | `A2_notebook.ipynb` | `70177711_A2_Report.pdf` | Completed & Verified |
| **Pool A** | **A3:** Dry Bean Variety Recognition | `A3_Dry_Bean_Varieties/` | `A3_notebook.ipynb` | `70177711_A3_Report.pdf` | SVM (RBF) — Macro-F1: **0.9366**, Acc: **92.65%** |
| **Pool B** | **B1:** NLP Text Classification & Modeling | `B1_Task/` | `B1_notebook.ipynb` | `70177711_B1_Report.pdf` | Completed & Verified |
| **Pool B** | **B2:** Wine Critic-Score Prediction | `B2_Wine_Review_Scores/` | `B2_notebook.ipynb` | `70177711_B2_Report.pdf` | Ridge ($\alpha=2.0$) — MAE: **1.1478**, RMSE: **1.4696**, $R^2$: **0.7741** |
| **Pool B** | **B3:** Clothing Reviews Sentiment & Ratings | `B3_Clothing_Reviews_Ratings/` | `B3_notebook.ipynb` | `70177711_B3_Report.pdf` | Completed & Verified |
| **Pool C** | **C1:** English-to-Urdu Neural Machine Translation | `C1_EN_UR_NMT/` | `C1_notebook.ipynb` | `70177711_C1_Report.pdf` | BiLSTM + Bahdanau Attention — Completed |
| **Pool C** | **C2:** Abstractive Summarisation (XSum) | `C2_Abstractive_Summarisation/` | `C2_notebook.ipynb` | `70177711_C2_Report.pdf` | `t5-small` (Beam $k=4$, $\text{3-gram}$ block) — ROUGE-1: **25.87**, ROUGE-2: **6.13**, ROUGE-L: **20.38** |
| **Pool C** | **C3:** Image Captioning (CNN-LSTM) | `C3_Image_Captioning/` | `C3_notebook.ipynb` | `70177711_C3_Report.pdf` | EfficientNet-B0 + Merge LSTM (Beam $k=3$) — BLEU-4: **19.18**, BLEU-1: **58.08** |

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Follow the instructions inside each task's `data/README.md` to download the dataset.
3. Open and execute each task's `.ipynb` notebook top-to-bottom.