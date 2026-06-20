# 🤖 Transformer Chatbot — Deep Learning

![Preview](preview.png)

A transformer-based conversational chatbot built and trained from scratch in Python. Implements the full transformer architecture — multi-head self-attention, positional encoding, encoder-decoder blocks — and trains it on dialogue data.

## Features

- **Custom Transformer Architecture** — Built from scratch with NumPy/PyTorch (no pre-trained LLMs)
- **Multi-Head Self-Attention** — Full attention mechanism implementation
- **Positional Encoding** — Sine/cosine positional embeddings
- **Training Pipeline** — Loss curves, checkpointing, and evaluation
- **Interactive Chat** — Run inference and chat with the trained model

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Python, PyTorch |
| Architecture | Transformer (Encoder-Decoder) |
| Notebook | Jupyter / Google Colab |

## Quick Start

Open the notebook in Jupyter or Google Colab:

```
Completed_Transformer_Chatbot_Assignment.ipynb
```

All training, evaluation, and inference code is self-contained in the notebook.

## Architecture

```
Input → Embedding + Positional Encoding
      → Multi-Head Self-Attention
      → Feed-Forward Network
      → Layer Normalization
      → Decoder Cross-Attention
      → Output Projection
```
