# 🚀 Vietnamese Language Model & Diacritics Restoration System

<p align="center">
  <b>NLP • Language Modeling • Vietnamese Processing • Beam Search</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PyTorch-red?logo=pytorch&style=flat-square">
  <img src="https://img.shields.io/badge/Dataset-Wikipedia_VI-green?style=flat-square">
  <img src="https://img.shields.io/badge/Tokenizer-SentencePiece-blue?style=flat-square">
  <img src="https://img.shields.io/badge/Model-LSTM-orange?style=flat-square">
</p>

---

## 📌 Overview

This project builds a **Vietnamese Language Model from scratch**, and applies it to:

### ✨ Core Tasks

* 🧠 **Language Modeling (LSTM / BiLSTM)**
* 🔤 **Subword Tokenization (SentencePiece - BPE)**
* 🇻🇳 **Vietnamese Text Cleaning Pipeline**
* 🔎 **Perplexity Evaluation**
* 🔤 **Diacritics Restoration (khôi phục dấu tiếng Việt)**
* 🎯 **Beam Search Decoding**

> ⚡ Entire system is implemented in a single `.ipynb` file (Colab-ready)

---

## ⚙️ Installation

```bash id="inst1"
pip install datasets torch sentencepiece pyvi
pip install scikit-learn pandas numpy nltk
pip install unidecode
```

---

## 📂 Dataset

### 🇻🇳 Vietnamese Wikipedia

```bash id="data1"
datasets.load_dataset("vietgpt/wikipedia_vi")
```

✔ Large-scale Vietnamese corpus
✔ Used for training language model

---

## 🧹 Data Preprocessing

### Text Cleaning Pipeline

```python id="clean1"
def clean_text(text):
```

✔ Remove HTML / XML tags
✔ Remove Wikipedia artifacts
✔ Normalize text
✔ Keep Vietnamese characters

---

### Filtering

✔ Remove short/noisy sentences
✔ Remove invalid lines

---

## 🔤 Tokenization

### SentencePiece (BPE)

```python id="spm1"
SentencePieceTrainer.train(...)
```

✔ Subword tokenization
✔ Vocabulary size: **32,000**
✔ Character coverage: **0.9995**

---

## 🧠 Models

### 1️⃣ LSTM Language Model

```python id="lstm1"
class LSTM_LM(nn.Module):
```

✔ Embedding + LSTM
✔ Predict next token

---

### 2️⃣ BiLSTM Language Model

```python id="bilstm1"
class BiLSTM_LM(nn.Module):
```

✔ Bidirectional context
✔ Stronger representation

---

## 🏋️ Training

```python id="train1"
train_lm(model, train_data)
```

### Settings:

* Optimizer: Adam
* Loss: CrossEntropy
* Gradient clipping
* Sequence length: 35

---

## 📊 Evaluation

### Perplexity

```python id="ppl1"
perplexity(model, test_data)
```

✔ Measures language fluency
✔ Lower = better

---

## 🧠 Accent Dictionary

```python id="dict1"
accent_dict = defaultdict(set)
```

✔ Map:

* `khong dau` → `có dấu`
* Example:

  * may → máy, mây
  * noi → nói, nơi

---

## 🎯 Diacritics Restoration

### Pipeline

1. Remove tone marks
2. Generate candidate words
3. Score sentence using LM
4. Select best sequence

---

### Beam Search

```python id="beam1"
restore_beam(sentence, model)
```

✔ Explore multiple candidates
✔ Keep top-k sequences
✔ Choose highest probability sentence

---

## 🎨 Example

### Input (No tone)

```id="ex1"
Toi rat thich hoc may
```

### Output

```id="ex2"
tôi rất thích học máy
```

---

### Another Example

```id="ex3"
Ha Noi la thu do Viet Nam
```

```id="ex4"
hà nội là thủ đô việt nam
```

---

## ▶️ How to Run

### ✅ Google Colab

1. Load dataset
2. Train SentencePiece
3. Train Language Model
4. Run restoration

Done ✅

---

## 📁 Project Structure

```id="struct1"
📦 vietnamese-lm
 ┣ 📜 vietnamese_lm.ipynb   # MAIN FILE
 ┣ 📜 vi_sp.model           # tokenizer
 ┣ 📜 vi.txt                # cleaned corpus
 ┗ 📜 README.md
```

---

## 🚀 Use Cases

* 🇻🇳 Vietnamese text normalization
* 📱 Keyboard input correction
* 🤖 Chatbot / NLP preprocessing
* 🧠 Language modeling research

---

## 💡 Key Highlights

* ✅ Build LM from scratch
* ✅ Custom tokenizer (BPE)
* ✅ Beam search decoding
* ✅ Real-world NLP application
* ✅ Strong Vietnamese processing

---

## 🚀 Future Improvements

* Replace LSTM → Transformer (GPT-like)
* Use larger dataset
* Train longer (10M+ tokens)
* Deploy API (FastAPI)
* Build typing assistant app

---

<p align="center">
🔥 Advanced NLP system for Vietnamese – bridging classic LM and real-world application
</p>

<p align="center">
⭐ Star this repo if you found it useful!
</p>
