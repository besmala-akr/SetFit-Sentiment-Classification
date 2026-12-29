# SetFit: Few-Shot Sentiment Classification

## Project Overview

This project explores **SetFit**, a few-shot learning framework for text classification, applied to binary sentiment analysis.

The objective is to evaluate whether a sentence-transformer-based model can achieve effective sentiment classification using only a small number of labeled training examples.

## Dataset

- **Dataset:** SST-2 (Stanford Sentiment Treebank)
- **Source:** `SetFit/sst2`
- **Task:** Binary sentiment classification
- **Classes:** Positive and Negative
- **Training samples:** 16 (8 positive and 8 negative)
- **Evaluation samples:** 872 validation examples

## Methodology

The project uses the SetFit framework with the `sentence-transformers/all-MiniLM-L6-v2` model.

SetFit works in two main phases:

1. **Contrastive fine-tuning:** The sentence transformer is trained on generated sentence pairs to bring examples with the same label closer in embedding space and separate examples with different labels.
2. **Classification head training:** A classification head is trained using the adapted sentence embeddings.

## Results

| Metric | Score |
|---|---:|
| Accuracy | 71.90% |
| Precision | 72.56% |
| Recall | 72.07% |
| F1-score | 72.32% |

A confusion matrix and error analysis are included in the notebook.

## Limitations

- The model was trained using only 16 labeled examples.
- Only one model configuration was evaluated.
- No baseline comparison was conducted.
- Evaluation was performed on the SST-2 validation split, not the test split.

## Technologies

- Python
- SetFit
- Sentence Transformers
- PyTorch
- Hugging Face Datasets
- Scikit-learn
- Jupyter Notebook

## How to Run

1. Clone this repository.
2. Install the required dependencies.
3. Open the notebook in Jupyter.
4. Run the notebook cells in order.

## Author

Master's project — Text Mining
