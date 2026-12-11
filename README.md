# Enzyme Protein Classifier

A bioinformatics AI project that classifies protein sequences as **enzyme** or **non-enzyme** from their amino-acid sequence alone.

The notebook `enzyme_clean_pipeline.ipynb` is the original project notebook, uploaded unchanged. It loads enzyme and non-enzyme protein sequences, cleans them, explores them, clusters similar proteins, builds sequence features, and compares machine-learning models.

## Results

| Model | Best threshold | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Gradient Boosting | 0.53 | 0.57 | 0.69 | **0.62** |
| Random Forest | 0.26 | 0.50 | 0.72 | 0.59 |
| Logistic Regression | 0.58 | 0.48 | 0.67 | 0.56 |

- Data loaded: **20,431 proteins** — 15,818 non-enzyme, 4,613 enzyme
- After cleaning: **20,197 proteins** (234 removed)
- Clustering: **17,957 clusters** from 3-mer similarity (threshold 0.5)
- Features: **421** — amino-acid composition (20) + dipeptide composition (400) + sequence length (1)
- Random Forest accuracy was 0.80, but enzyme recall was only 0.16 at the default threshold, which is why threshold tuning and model comparison were needed.
- The saved Gradient Boosting model classified a lysozyme sequence as Enzyme with **0.78 probability**.
- On a separate E. coli test set of 4,358 proteins, the model scored accuracy 0.77, enzyme precision 0.73 and enzyme recall 0.66.

## Pipeline, cell by cell

The notebook has 13 cells:

1. **Setup** — install Biopython.
2. **Load data** — read `enzymes.fasta` (label 1) and `non_enzymes.fasta` (label 0) with Biopython, build a table with id, sequence, label and length. Output: 20,431 proteins.
3. **Check label conflicts** — verify no sequence appears with both labels. Output: 0 conflicts.
4. **Clean** — drop duplicate sequences, keep only the 20 standard amino acids, keep lengths 50–5000. Output: 234 removed, 20,197 left.
5. **Explore** — plot protein-length distributions and average amino-acid composition for enzyme vs non-enzyme.
6. **Cluster** — 3-mer CountVectorizer with cosine similarity ≥ 0.5, connected components. Output: 17,957 clusters, 16,829 single-protein clusters, largest cluster 40 proteins, 38 clusters containing both classes.
7. **Features and Random Forest** — amino-acid + dipeptide composition + length (421 features), cluster-aware train/test split (GroupShuffleSplit, 16,237 train / 3,960 test), Random Forest with 300 trees. Output: accuracy 0.80, enzyme recall 0.16.
8. **Tune the threshold** — test decision thresholds 0.5 down to 0.2. Best F1 0.58 at threshold 0.25.
9. **Compare models** — Random Forest vs Gradient Boosting vs Logistic Regression, each at its best-F1 threshold. Gradient Boosting wins (F1 0.62).
10. **Save the best model** — save Gradient Boosting with threshold 0.53 to `enzyme_model.pkl`, define `predict_protein()`, test it on a lysozyme sequence. Output: Enzyme, 0.78 probability.
11. **Setup again** — install Biopython (second session).
12. **Test on E. coli data** — load the saved model, test on 4,358 E. coli proteins. Output: accuracy 0.77, enzyme precision 0.73, recall 0.66.
13. **Confusion matrix breakdown** — 2,185 non-enzymes correct, 431 wrongly called Enzyme, 591 enzymes missed, 1,151 enzymes correct.

## How to run

1. Put `enzymes.fasta` and `non_enzymes.fasta` next to the notebook (data files are not included in this repo).
2. Open `enzyme_clean_pipeline.ipynb` in Google Colab or Jupyter.
3. Run the cells in order, top to bottom.
4. For the E. coli test (cells 11–13), also place `ecoli_enzymes.fasta` and `ecoli_non_enzymes.fasta` next to the notebook, plus the saved `enzyme_model.pkl` from cell 10.

## Requirements

See `requirements.txt`. Main libraries: Biopython, pandas, NumPy, scikit-learn, SciPy, matplotlib, joblib.

## Files

- `enzyme_clean_pipeline.ipynb` — the original project notebook (unchanged)
- `requirements.txt` — Python dependencies
- `.gitignore` — data files, saved model and caches are not tracked

## Author

Syed Asim — AI student at Agriculture University Peshawar, Pakistan.
Certificates: Microsoft Azure AI Fundamentals; NAVTTC AI, Machine Learning & Deep Learning; Helping Hand AI Fundamentals (all at Corvit Network Institute Peshawar LTD).
