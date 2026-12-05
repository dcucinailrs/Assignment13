# Assignment13
# GPT-2 Fine-Tuning & Text Generation

An end-to-end implementation of Generative Pre-trained Transformers (GPT-2) for domain-specific text generation, built with PyTorch and Hugging Face Transformers in Google Colab.

## Overview
This project explores the architecture and practical application of causal language models by:
1. Downloading and preprocessing public-domain literature (Alice's Adventures in Wonderland) from Project Gutenberg.
2. Fine-tuning a pre-trained `gpt2` model on fixed-length token sequences.
3. Visualizing cross-entropy training loss across epochs using `Matplotlib`.
4. Demonstrating a practical Creative Writing Assistant using controlled decoding strategies (`temperature`, `top_k`, and `top_p`).

## Repository Structure
├── Assignment13.ipynb        # Main Google Colab notebook with data prep, training, and demo
├── Reportassignment13.pdf    # 3-page analytical report covering GPT architecture, results, and ethics
└── README.md                 # Project setup instructions
