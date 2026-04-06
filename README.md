# POS Tagging and Chunking using BERT/DistilBERT

##  Overview

This project implements Part-of-Speech (POS) Tagging and Chunking using transformer-based models such as BERT/DistilBERT. The model is fine-tuned using the CoNLL-2003 dataset to perform token classification tasks.


##  Objectives

- Perform POS Tagging using transformer models  
- Perform Chunking using token classification  
- Train models using CoNLL-2003 dataset  
- Evaluate performance using standard metrics  


##  Dataset

Dataset Used: **CoNLL-2003**

Contains:

- Words (tokens)  
- POS tags  
- Chunk tags  
- Named Entity tags  


##  Model

Pretrained Model:

- distilbert-base-uncased  

Task:

- Token Classification  


##  Technologies Used

- Python  
- Hugging Face Transformers  
- Hugging Face Datasets  
- PyTorch  
- SeqEval  


##  Workflow

1. Load dataset  
2. Tokenize sentences  
3. Align labels  
4. Train POS model  
5. Train Chunk model  
6. Evaluate results  
7. Generate predictions  


##  Evaluation Metrics

- Precision  
- Recall  
- F1 Score  
- Accuracy  


##  Result

The trained models successfully perform POS tagging and chunking using transformer-based architectures.
