# IMDB Sentiment Analysis (RNN)

A PyTorch Recurrent Neural Network (RNN) that classifies movie reviews from the IMDB dataset as **Positive** or **Negative**.

## Goal
Take raw movie reviews, turn them into numerical features with TF-IDF, and train a binary classification RNN to predict sentiment.

*(Note: The IMDB dataset isn't included in this folder because of its file size.)*

## How It Works
- **Text prep & TF-IDF:** Cleaned the review text and converted it into vectors using `TfidfVectorizer` (capped at `5,000` features).
- **Split & setup:** 80/20 train-test split (`random_state=42`), converted to PyTorch tensors, and loaded in batches of `64` with `TensorDataset` and `DataLoader`.
- **Model:** Simple feedforward-style RNN pipeline:
  `Review Text → TF-IDF (5,000 features) → RNN (1 layer, hidden size 128) → Fully Connected Layer → Sigmoid (Positive / Negative)`
- **Training:** `Adam` optimizer for `10` epochs.

## Result

| Metric | Value |
|---|---|
| Test Accuracy | `82.85%` |

## Files
- `rnn_for__sentiment_analysis.ipynb` — Full notebook with preprocessing, training, and evaluation
- `README.md` — Project summary

## Next Steps I'd Like to Try
- Swap the simple RNN for an LSTM or GRU
- Try pretrained word embeddings (Word2Vec / GloVe) instead of TF-IDF
- Wrap it in a simple FastAPI or Streamlit app

## Tools Used
`Python` · `PyTorch` · `Pandas` · `NumPy` · `Scikit-learn`
