# ADE Extraction: BioBERT vs. BiLSTM

Comparing a domain-specific transformer (BioBERT) against a from-scratch BiLSTM baseline on two biomedical NLP tasks: named entity recognition (NER) and relation extraction (RE) for drug–adverse-event (ADE) pairs in free text. Built for SI630 (Natural Language Processing) at the University of Michigan.

## Overview

Adverse drug events are frequently described in unstructured clinical and biomedical text, but rarely captured in a structured, queryable form. This project builds an end-to-end pipeline that (1) tags DRUG and ADVERSE EVENT spans in a sentence (NER), and (2) classifies whether a sentence actually describes a drug–ADE relationship (RE). Both tasks are trained twice — once with a lightweight BiLSTM as a baseline, and once by fine-tuning BioBERT (dmis-lab/biobert-base-cased-v1.1), a transformer pretrained on PubMed abstracts and PMC full-text — to measure how much domain-specific pretraining actually buys you.

## Data

ADE Corpus V2 (ade-benchmark-corpus/ade_corpus_v2 on HuggingFace Datasets), loaded directly in the notebook via load_dataset. The NER configuration (Ade_corpus_v2_drug_ade_relation) provides drug/effect character spans per sentence, converted here to BIO tags; the classification configuration (Ade_corpus_v2_classification) provides sentence-level positive/negative relation labels. Data is split 80/10/10 train/validation/test with a fixed seed.

## Models

BiLSTM baseline: token embeddings trained from scratch, fed through a bidirectional LSTM, with a linear classification head — per-token for NER, mean-pooled for RE.

BioBERT: dmis-lab/biobert-base-cased-v1.1, fine-tuned end-to-end via Hugging Face Trainer — AutoModelForTokenClassification for NER, AutoModelForSequenceClassification for RE.

## Results

| Task | Metric | BiLSTM | BioBERT | Gain |
|---|---|---|---|---|
| NER – Drug | F1 | 69.06% | 81.06% | +12.00 |
| NER – Adverse Event | F1 | 37.51% | 58.60% | +21.09 |
| Relation Extraction | F1 (positive class) | 75.57% | 92.91% | +17.34 |

BioBERT's advantage is largest on the Adverse Event entity type — the harder, more lexically diverse span to recognize — which is where domain-specific pretraining earns its keep. The gain is smaller (though still substantial) on drug names, which are comparatively easier for a generic model to pick up on, and on relation classification, which is a coarser sentence-level task.

## Repository contents

SI630_project_code.ipynb contains the full pipeline: data loading, BIO tagging, both BiLSTM models, both BioBERT fine-tuning runs, and evaluation (seqeval for NER, scikit-learn for RE). SI630_Final_Report.pdf is the accompanying written report with full methodology, error analysis, and discussion.
Trained model checkpoints, Weights & Biases logs, and TensorBoard event files from the original training runs are not included here — they're large (400MB+ per checkpoint) and not needed to read or rerun the pipeline; BioBERT fine-tuning from the notebook reproduces them in a few minutes on a single GPU.
