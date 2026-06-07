# BERT Attention Visualizer

Visualizes self-attention weights from BERT when predicting a masked token.

<img width="560" height="560" alt="Attention_Layer8_Head7" src="https://github.com/user-attachments/assets/051470d6-ec9f-4ed4-8902-a4ca8a04a9d1" />


## What it does

- Takes a sentence with `[MASK]` (e.g., "I went to the [MASK] to buy milk")
- Runs BERT-base-uncased to predict the top K masked words
- Extracts attention weights from all 12 layers and 12 heads
- Generates a diagram for each head (PNG files)

## Interesting observations

From analyzing the attention patterns:

**Layer 4, Head 10** — Determiners attend to their following words.  
Example: "he ran up the stairs briskly and saw his [MASK]!" — the determiner "his" looks ahead to the noun.

**Layer 8, Head 7** — Subject pays attention to the verb.  
Example: "I cannot [MASK] you enough." — "I" attends to the verb position.

## Usage

```bash
pip install -r requirements.txt
python mask.py
```

Type a sentence with `[MASK]`. Example: `The cat sat on the [MASK] .`

## Files

- `mask.py` — main script
- `requirements.txt` — dependencies
- `analysis.md` — my notes on what specific attention heads do

## Requirements

- Python 3.8+
- TensorFlow
- Transformers (Hugging Face)
- Pillow

## Acknowledgments

Project from CS50's Introduction to Artificial Intelligence with Python (Harvard/edX).
