# 📚 Explainable Semantic Book Recommendation System using Sentence-BERT and Gemini 2.5 Flash

## Overview

This project presents an **Explainable Semantic Book Recommendation System** that recommends books based on their semantic meaning instead of simple keyword matching. The system uses **Sentence-BERT (SBERT)** to generate contextual embeddings for book descriptions and computes semantic similarity using **Cosine Similarity**.

To improve recommendation transparency, **Google Gemini 2.5 Flash** generates natural language explanations describing why a particular book is recommended. A **TF-IDF-based recommendation model** is also implemented as a baseline for performance comparison.

---

## Features

- Semantic book recommendations using Sentence-BERT
- Cosine Similarity-based retrieval
- Explainable AI using Gemini 2.5 Flash
- TF-IDF baseline comparison
- Google Books Dataset (15,147 books)
- Google Colab implementation
- Research paper included

---

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming Language |
| Google Colab | Development Environment |
| Pandas | Data Processing |
| NumPy | Numerical Computing |
| Sentence-BERT | Semantic Embeddings |
| Scikit-learn | TF-IDF & Cosine Similarity |
| Google Gemini 2.5 Flash | Explainable AI |
| GitHub | Version Control |

---

# System Architecture

![Architecture](images/10_architecture.png)

---

# Workflow

![Workflow](images/11_workflow.png)

---

# Dataset

**Dataset:** Google Books Dataset

- Total Books: **15,147**
- Features Used:
  - Title
  - Description
  - Authors
  - Categories

---

# Methodology

The recommendation system follows these steps:

1. Load the Google Books Dataset
2. Perform data preprocessing
3. Generate semantic embeddings using Sentence-BERT
4. Compute cosine similarity between books
5. Retrieve Top-5 semantic recommendations
6. Generate natural language explanations using Gemini 2.5 Flash
7. Compare results with a TF-IDF baseline

---

# Project Screenshots

## Project Overview

![Project Overview](images/01_project_overview.png)

---

## Dataset Loaded

![Dataset](images/02_dataset_loaded.png)

---

## Data Preprocessing

![Preprocessing](images/03_data_preprocessing.png)

---

## Sentence-BERT Embeddings

![Embeddings](images/04_sbert_embeddings.png)

---

## Cosine Similarity Matrix

![Similarity](images/05_cosine_similarity.png)

---

## Recommendation Output

![Recommendation](images/06_recommendation_output.png)

---

## Explainable Recommendation (Gemini 2.5 Flash)

![Explanation](images/07_gemini_explanation.png)

---

## TF-IDF Baseline

![TF-IDF](images/08_tfidf_baseline.png)

---

## Model Comparison

![Comparison](images/09_model_comparison.png)

---

# Sample Recommendation

**Input Book**

```
Public Secrets
```

**Recommended Book**

```
Bed of Roses
```

**Generated Explanation**

> The recommendation system suggests **Bed of Roses** because it shares similar themes, emotional storytelling, strong character development, and relationship-driven narratives with **Public Secrets**. Sentence-BERT captures these semantic similarities, while Gemini 2.5 Flash provides a human-readable explanation to improve transparency and user trust.

---

# Project Structure

```text
Explainable-Semantic-Book-Recommendation-System/
│
├── notebooks/
│   └── Explainable_Semantic_Book_Recommendation_System.ipynb
│
├── data/
│   └── google_books_dataset.csv
│
├── images/
│   ├── 01_project_overview.png
│   ├── 02_dataset_loaded.png
│   ├── 03_data_preprocessing.png
│   ├── 04_sbert_embeddings.png
│   ├── 05_cosine_similarity.png
│   ├── 06_recommendation_output.png
│   ├── 07_gemini_explanation.png
│   ├── 08_tfidf_baseline.png
│   ├── 09_model_comparison.png
│   ├── 10_architecture.png
│   └── 11_workflow.png
│
├── paper/
│   └── Research_Paper.pdf
│
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

---

# Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Explainable-Semantic-Book-Recommendation-System.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# Usage

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Upload the Google Books dataset.
3. Run all cells.
4. Enter a book title.
5. View the Top-5 recommendations.
6. Generate explainable recommendations using Gemini 2.5 Flash.

---

# Results

- Sentence-BERT provides more context-aware recommendations than TF-IDF.
- Cosine Similarity effectively identifies semantically related books.
- Gemini 2.5 Flash improves recommendation transparency through natural language explanations.
- The proposed framework demonstrates improved recommendation quality compared to traditional keyword-based methods.

---

# Future Work

- Personalized user-based recommendations
- Hybrid recommendation system
- Collaborative filtering integration
- Multi-language book recommendations
- Web application using Streamlit or Flask
- Real-time recommendation API

---

# Research Paper

The complete research paper is available in the **paper/** directory.

---

# Author

**Duggi Vineela**

M.Tech in Computer Science and Engineering  
KL University, India

---

