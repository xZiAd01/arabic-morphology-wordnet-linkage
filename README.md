# Arabic Morphology from English WordNet Linkage (NLTK / WordNet)

This notebook explores **Arabic morphology** using links derived from **English WordNet** (via NLTK + WordNet/OMW).
It includes utilities to:
- Extract Arabic lemmas connected to English WordNet synsets
- Guess Arabic roots (heuristics)
- Detect common verb patterns (e.g., Form I/II/VIII/X…)
- Perform basic **verb inflection** (past/present/imperative)
- Perform basic **noun inflection** (singular/dual forms)

> This is a notebook-based project (assignment-style). The goal is clarity and experimentation, not production-grade morphology.

## Tech Stack
- Python
- NLTK (WordNet + OMW)
- Regex-based heuristics

## Setup

### 1) Create environment (recommended)
```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows
# .venv\Scripts\activate
```
### 2) Install dependencies
```bash
pip install -r requirements.txt
```
### 3) Download NLTK resources (inside Python once)
```
import nltk
nltk.download("wordnet")
nltk.download("omw-1.4")
```
Run
```
jupyter notebook
```
Open 3.1_final.ipynb and run cells in order.
## Configuration Notes

- The morphology here is rule/heuristic-based (not a full morphological analyzer).

- Outputs depend on WordNet/OMW coverage and the heuristics used.
