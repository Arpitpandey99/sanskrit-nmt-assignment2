# Sanskrit to English Neural Machine Translation
### NLU Assignment 2 — IIT Jodhpur

## Task
Build a sequence-to-sequence model to translate Sanskrit text into English.

## Pre-trained Model Disclosure
This project uses **Helsinki-NLP/opus-mt-mul-en** from the Hugging Face Hub as the base model. It is a MarianMT encoder-decoder transformer pre-trained on the OPUS multilingual corpus. The model is fine-tuned on the provided Sanskrit-English training data (10,000 sentence pairs). No external APIs are used.

## Files
| File | Description |
|------|-------------|
| `NMT_Final_Submission.ipynb` | Full training + evaluation notebook (used to produce submitted results) |
| `NMT_Evaluation.ipynb` | Evaluation notebook for private test set — run this during class evaluation |

## Setup
Run on Google Colab (T4 GPU recommended).

1. Upload all dataset CSV files to `/content/`
2. Open the notebook and run all cells

## Results (Provided Test Set)
| Metric | Dev | Test |
|--------|-----|------|
| BLEU | 0.2913 | 0.2873 |
| BERTScore F1 | 0.5500 | 0.5559 |
| Inference Time | — | 46.7s |
| Parameters | — | 77,518,848 |

## Model Architecture
- **Base**: Helsinki-NLP/opus-mt-mul-en (MarianMT)
- **Encoder**: 6-layer Transformer encoder
- **Decoder**: 6-layer Transformer decoder with cross-attention
- **Tokenizer**: SentencePiece
- **Fine-tuning**: AdamW, lr=2e-5, 5 epochs, batch size 16

## References
- Helsinki-NLP OPUS-MT Models: https://huggingface.co/Helsinki-NLP
- OPUS Corpus: https://opus.nlpl.eu/
