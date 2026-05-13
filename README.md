# Next Word Prediction using LSTM

This project is a Deep Learning based Next Word Prediction system built using TensorFlow and LSTM.

The model predicts the next possible word based on the input sequence provided by the user.

---

## Features

- Next word prediction using LSTM
- Trained on text dataset
- Streamlit frontend
- Tokenizer and sequence padding
- TensorFlow/Keras model

---

## Tech Stack

- Python
- TensorFlow / Keras
- Streamlit
- NumPy
- Pandas
- Scikit-learn

---

## Project Structure

```bash
next-word-prediction/
│
├── app.py
├── lstm_model.h5
├── tokenizer.pkl
├── max_len.pkl
├── quote_dataset.csv
├── Next_word_prediction.ipynb
├── requirements.txt
├── README.md
└── .gitignore


#  How It Works

1. User enters a sentence or seed text.
2. The text is tokenized using the saved tokenizer.
3. Input sequence is padded according to maximum sequence length.
4. The sequence is passed to the trained LSTM model.
5. The model predicts the most probable next word.
6. Output is displayed on the Streamlit interface.

#  Future Improvements

-  Transformer-based architecture
-  Multi-word sentence generation
-  Improved UI/UX
-  Larger and cleaner dataset
-  Deployment on Streamlit Cloud / Render

#  Author

### Uday Jain