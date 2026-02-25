# Gemma2 Finetuning using IRIS Data

## 📌 Overview
This project demonstrates how a Large Language Model (LLM) can be adapted for a traditional classification task by finetuning **Gemma2-2B-IT** on the IRIS dataset using **Vertex AI**.

The experiment compares two finetuning strategies:

- **Version 1 (V1):** Raw tabular IRIS data  
- **Version 2 (V2):** IRIS data transformed into natural language descriptions to better leverage LLM capabilities  

The goal is to evaluate how **data representation** affects LLM performance on structured data tasks.

---

## 🎯 Assignment Objectives
- Finetune Gemma2-2B-IT using Vertex AI  
- Convert tabular IRIS data into LLM-friendly format  
- Evaluate model performance using appropriate metrics  
- Compare performance between raw vs descriptive data  
- Validate improvements through evaluation results  

---

## 🧱 Project Architecture

```
├── data/
│ ├── iris.csv
│ ├── iris_tune_v1.jsonl
│ ├── iris_eval_v1.jsonl
│ ├── iris_tune_v2.jsonl
│ └── iris_eval_v2.jsonl
├── data_preprocessing_workbench.ipynb
├── mlops-assignment-10-kaggle.ipynb
└── README.md
```

---

## 📂 Files Description

### 1️⃣ `data` folder
Contains all datasets used for finetuning and evaluation.

**Contents**
- `iris.csv` → Original IRIS dataset  
- `iris_tune_v1.jsonl` → Training data (raw format)  
- `iris_eval_v1.jsonl` → Evaluation data (raw format)  
- `iris_tune_v2.jsonl` → Training data (descriptive format)  
- `iris_eval_v2.jsonl` → Evaluation data (descriptive format)  

---

### 2️⃣ `data_preprocessing_workbench.ipynb`
**Purpose**
- Data preparation and transformation  

**Key Steps**
- Load IRIS dataset  
- Create **V1 dataset** (raw feature values)  
- Create **V2 dataset** (natural language descriptions)  
- Convert datasets to JSONL format for LLM finetuning  
- Upload datasets to Google Cloud Storage  

---

### 3️⃣ `mlops-assignment-10-kaggle.ipynb`
**Purpose**
- Run inference using the finetuned model  

**Key Steps**
- Load finetuned model  
- Perform predictions with GPU acceleration  
- Evaluate results  

---

## 🔄 Project Workflow

1️⃣ Load and preprocess IRIS dataset  
2️⃣ Generate two finetuning datasets (V1 and V2)  
3️⃣ Upload datasets to Google Cloud Storage  
4️⃣ Finetune Gemma2 model using Vertex AI Model Garden  
5️⃣ Export finetuned model to GCS  
6️⃣ Download model and run inference in Kaggle notebook  
7️⃣ Compare evaluation metrics between V1 and V2  

---

## 🧪 Experiment Design

| Version | Data Format | Purpose |
|--------|------------|--------|
| **V1** | Raw numeric features | Baseline performance |
| **V2** | Natural language descriptions | Test LLM-optimized representation |

---

## 📊 Insights

- LLMs perform better when data is expressed in **natural language context**
- Data representation plays a critical role in LLM finetuning success
- Demonstrates feasibility of using LLMs for structured classification tasks

---

## 🛠️ Tech Stack

- Vertex AI  
- Gemma2-2B-IT  
- Python  
- Jupyter Notebook  
- Google Cloud Storage  
- Kaggle (GPU inference)  

---

## 🎥 Video Presentation  
[▶️ Click Here](https://drive.google.com/file/d/1hVnLxYVmdM78yJQK44uRfk8EgDsJw7zq/view?usp=drive_link)
