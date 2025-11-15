# Urdu-Transformer-Chatbot 

Urdu Transformer Chatbot
A custom Urdu conversational chatbot built from scratch using a Transformer Encoder–Decoder architecture with Multi-Head Attention.
The model generates context-aware Urdu responses without using pre-trained models.
A Streamlit/Gradio interface is provided for real-time chatbot interaction.

Table of Contents


Project Overview


Dataset


Preprocessing


Model Architecture


Training & Hyperparameters


Evaluation


Inference & UI


Download Trained Model


Folder Structure


Installation


Usage


Contributions


License



Project Overview
This project implements a Transformer-based Urdu chatbot from scratch using PyTorch.
Key features:


Multi-Head Attention for contextual understanding


Positional Encoding


Feed-Forward networks in encoder-decoder


Teacher-forcing during training


Streamlit/Gradio interface for real-time Urdu conversation



Dataset
We used the Urdu Conversational Dataset from Kaggle:
Urdu Dataset 20,000


Training Split: 80%


Validation Split: 10%


Test Split: 10%



Preprocessing


Normalize Urdu text (remove diacritics, standardize Alef and Yeh)


Tokenize sentences and build vocabulary


Split dataset: Train/Validation/Test


Prepare sequences for Transformer input



Model Architecture


Encoder–Decoder Transformer from scratch


Multi-Head Attention captures context


Positional Encoding


Feed-Forward Layers


Token-by-token decoding in the decoder


Suggested hyperparameters:
ParameterValueEmbedding Dimensions256 / 512Heads2Encoder Layers2Decoder Layers2Dropout0.1 – 0.3Batch Size32 / 64Learning Rate1e-4 – 5e-4 (Adam)

Training


Teacher-forcing used for faster convergence


Save best model based on validation BLEU score


Training scripts available in /scripts



Evaluation
Automatic Metrics:


BLEU


ROUGE-L


chrF


Perplexity


Human Evaluation:


Fluency, Relevance, Adequacy (1–5 scale)


Qualitative Examples:
InputOutput"آپ کیسے ہیں؟""میں بالکل ٹھیک ہوں، شکریہ!""آج موسم کیسا ہے؟""آج موسم خوشگوار ہے۔"

Inference & UI


Streamlit/Gradio interface for real-time interaction


Features:


Urdu input box


Generated reply display


Conversation history


Decoding strategy (Greedy / Beam Search)




Proper Urdu right-to-left rendering



Download Trained Model
The trained model (best_model.pth) is too large for GitHub.
Download from Google Drive:
👉 Download best_model.pth
Load model in code:
import torch
from model import TransformerModel

model = TransformerModel(...)
model.load_state_dict(torch.load("best_model.pth", map_location="cpu"))
model.eval()


Folder Structure
Urdu-Transformer-Chatbot/
│
├── data/                     # Preprocessed datasets
├── scripts/                  # Training, preprocessing, evaluation scripts
├── models/                   # Model files (not included in repo)
├── app.py                    # Streamlit/Gradio interface
├── README.md
└── best_model.pth            # Download separately from Google Drive


Installation


Clone the repository:


git clone https://github.com/Hareshjethani/Urdu-Transformer-Chatbot.git
cd Urdu-Transformer-Chatbot



Install dependencies:


pip install -r requirements.txt



Download best_model.pth from Google Drive and place in project folder.



Usage


Run Streamlit App:


streamlit run app.py



Run Gradio App (optional):


python app.py



Enter Urdu text → Get bot reply



Contributions


Contributions welcome via pull requests


Issues can be reported in GitHub issues tab



License
This project is licensed under MIT License.

I can also make a requirements.txt file with all the necessary packages for your repo so anyone can run your chatbot easily.
Do you want me to make that too?
