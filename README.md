# Urdu Transformer Chatbot

A custom **Urdu conversational chatbot** built from scratch using a **Transformer Encoder–Decoder** architecture with **Multi-Head Attention**.  
The model generates **context-aware Urdu responses** without using pre-trained models.  

A Streamlit/Gradio interface is provided for **real-time chatbot interaction**.

---

## Table of Contents
1. [Project Overview](#project-overview)  
2. [Dataset](#dataset)  
3. [Preprocessing](#preprocessing)  
4. [Model Architecture](#model-architecture)  
5. [Training & Hyperparameters](#training--hyperparameters)  
6. [Evaluation](#evaluation)  
7. [Inference & UI](#inference--ui)  
8. [Download Trained Model](#download-trained-model)  
9. [Folder Structure](#folder-structure)  
10. [Installation](#installation)  
11. [Usage](#usage)  
12. [Contributions](#contributions)  
13. [License](#license)

---

## Project Overview

This project implements a Transformer-based Urdu chatbot **from scratch** using PyTorch.  
Key features:  
- Multi-Head Attention for contextual understanding  
- Positional Encoding  
- Feed-Forward networks in encoder-decoder  
- Teacher-forcing during training  
- Streamlit/Gradio interface for real-time Urdu conversation  

---

## Dataset

We used the **Urdu Conversational Dataset** from Kaggle:

[Urdu Dataset 20,000](https://www.kaggle.com/datasets/muhammadahmedansari/urdu-dataset-20000)

- **Training Split:** 80%  
- **Validation Split:** 10%  
- **Test Split:** 10%

---

## Preprocessing

1. Normalize Urdu text (remove diacritics, standardize Alef and Yeh)  
2. Tokenize sentences and build vocabulary  
3. Split dataset: Train/Validation/Test  
4. Prepare sequences for Transformer input  

---

## Model Architecture

- **Encoder–Decoder Transformer** from scratch  
- **Multi-Head Attention** captures context  
- **Positional Encoding**  
- **Feed-Forward Layers**  
- **Token-by-token decoding** in the decoder  

### Suggested hyperparameters:

| Parameter            | Value                  |
|---------------------|-----------------------|
| Embedding Dimensions | 256 / 512             |
| Heads                | 2                     |
| Encoder Layers       | 2                     |
| Decoder Layers       | 2                     |
| Dropout              | 0.1 – 0.3             |
| Batch Size           | 32 / 64               |
| Learning Rate        | 1e-4 – 5e-4 (Adam)   |

---

## Training

- **Teacher-forcing** used for faster convergence  
- **Save best model** based on **validation BLEU score**  
- Training scripts available in `/scripts`  

---

## Evaluation

**Automatic Metrics:**  
- BLEU  
- ROUGE-L  
- chrF  
- Perplexity  

**Human Evaluation:**  
- Fluency, Relevance, Adequacy (1–5 scale)  

**Qualitative Examples:**

| Input                          | Output                        |
|--------------------------------|-------------------------------|
| "آپ کیسے ہیں؟"                  | "میں بالکل ٹھیک ہوں، شکریہ!"  |
| "آج موسم کیسا ہے؟"             | "آج موسم خوشگوار ہے۔"         |

---

## Inference & UI

- Streamlit/Gradio interface for real-time interaction  
- Features:  
  - Urdu input box  
  - Generated reply display  
  - Conversation history  
  - Decoding strategy (Greedy / Beam Search)  
- Proper Urdu **right-to-left rendering**

---

## Download Trained Model

The trained model (`best_model.pth`) is too large for GitHub.  
Download from Google Drive:

👉 **[Download best_model.pth](https://drive.google.com/file/d/1pKq9jFWmbe_Hhisqr7opphTF9fV4loA-/view?usp=drive_link)**

**Load model in code:**

```python
import torch
from model import TransformerModel

model = TransformerModel(...)
model.load_state_dict(torch.load("best_model.pth", map_location="cpu"))
model.eval()
