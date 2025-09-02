# Seq2Seq Neural Machine Translation (NMT)

This project implements a **Sequence-to-Sequence (Seq2Seq) model** with an **Encoder-Decoder architecture** using TensorFlow and Keras.  
The task is **Neural Machine Translation (NMT)**, where the model translates sentences from one language to another.

---

## 📌 Project Structure

```
seq2seq-nmt/
│── data/                    # Dataset files (e.g., parallel corpus)
│── notebooks/               # Jupyter Notebooks for training & experimentation
│── models/                  # Saved models (encoder, decoder, full seq2seq)
│── src/                     # Source code files
│   │── preprocess.py        # Data preprocessing & tokenization
│   │── model.py             # Encoder-Decoder model architecture
│   │── train.py             # Training script
│   │── inference.py         # Inference (translation) functions
│── requirements.txt         # Python dependencies
│── README.md                # Project documentation
```

---

## ⚙️ Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/your-username/seq2seq-nmt.git
cd seq2seq-nmt
pip install -r requirements.txt
```

---

## 📂 Data Preprocessing

The function below tokenizes the input text into words:

```python
def tok_split_word2word(data):
    return data.split()
```

**Input:** `"hello world"`  
**Output:** `["hello", "world"]`

This helps the model treat each word separately instead of processing the full sentence as one token.

---

## 🏗️ Model Architecture

The Seq2Seq model has three parts:

### Encoder
- Takes the input sentence (in source language).
- Encodes it into a fixed-size context vector.

### Decoder
- Takes the encoder's context vector.
- Generates the target sentence word by word.

### Seq2Seq Model (training model)
- Combines Encoder + Decoder.
- Used during training only.

---

## 🎯 Why Return Three Models?

The function returns:

```python
return model, encoder_model, decoder_model
```

- **model** → Full seq2seq model (used for training).
- **encoder_model** → Used during inference to encode input sentence.
- **decoder_model** → Used during inference to generate translations step by step.

⚠️ **We separate them because in training we feed the whole target sequence at once, but in inference we must predict one word at a time.**

---

## 📚 Training

Run the training script:

```bash
python src/train.py
```

This will:
- Preprocess the dataset
- Train the Seq2Seq model
- Save the models into `models/`

---

## 🔎 Inference (Translation)

After training, run inference:

```bash
python src/inference.py
```

The script:
1. Loads the saved `encoder_model` and `decoder_model`.
2. Encodes an input sentence.
3. Generates translation word by word until the end-of-sequence token (`<eos>`) is reached.

---

## 📊 Example

**Input (English):**
```
I love machine learning
```

**Output (French):**
```
J'aime l'apprentissage automatique
```

---

## 📦 Requirements

Create a `requirements.txt` file:

```
tensorflow
numpy
pandas
```

Install using:

```bash
pip install -r requirements.txt
```

---

## 📖 References

- [Sequence to Sequence Learning with Neural Networks](https://arxiv.org/abs/1409.3215) (Sutskever et al.)
- [TensorFlow Seq2Seq Tutorial](https://www.tensorflow.org/text/tutorials/nmt_with_attention)

---

## ✨ Author

**Zeyad Ahmed**  
AI & Data Science Engineer
