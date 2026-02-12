# AI PubMed Article Search and APA Bibliography Generator

This project is a lightweight AI-assisted literature search workflow for biomedical articles on PubMed. It builds a PubMed query from user criteria, retrieves relevant records, ranks them by semantic similarity (TF-IDF and optional embeddings), and generates APA-style references (plus a JSON output that can be reused in a web app).

## What this notebook does

- Build a PubMed query from:
  - topic/theme
  - keywords
  - date range (YYYY:YYYY)
  - optional authors filter
- Retrieve up to a configurable maximum number of articles from PubMed (MEDLINE format).
- Create a clean dataframe with title, abstract, authors, journal, date, DOI, PMID.
- Rank results using:
  - TF-IDF cosine similarity (always)
  - Sentence embeddings (optional, if available)
- Automatically select the best scoring method (TF-IDF vs embeddings) based on average performance on the Top-N results.
- Generate APA-style references (including DOI and PMID when available).
- Export an API-ready JSON list for downstream usage.

## Tech stack

- PubMed access via NCBI Entrez (Biopython)
- Ranking: scikit-learn (TF-IDF + cosine similarity)
- Optional embeddings: sentence-transformers (`all-MiniLM-L6-v2`)
- Data handling: pandas, numpy

## Requirements

- Python 3.9+ recommended
- Jupyter Notebook / JupyterLab

Install dependencies (the notebook also includes a cell for this):
```bash``
pip install biopython pandas scikit-learn numpy sentence-transformers

## Authors
- Gatigbene BOMBOMA
- Nathan Ebina-Epomo
- Maxime Ivan Youyidia




