# 🚀 GPT-2 From Scratch (Custom Implementation)

## 📌 Overview

This project is a **from-scratch implementation of the GPT-2 architecture**, built without relying on high-level libraries like HuggingFace Transformers.

The goal was to deeply understand how large language models work internally — from token embeddings to autoregressive text generation.

---

## 🧠 Architecture Details

The model includes all core components of GPT-2:

* Token Embeddings + Positional Embeddings
* Multi-Head Self-Attention
* Causal Masking (for autoregressive generation)
* Residual (Skip) Connections
* Layer Normalization
* Feed-Forward Network (MLP Block)

---

## ⚙️ Model Configuration

| Parameter           | Value  |
| ------------------- | ------ |
| Vocabulary Size     | 50,257 |
| Context Length      | 1024   |
| Embedding Dimension | 768    |
| Attention Heads     | 12     |
| Transformer Layers  | 12     |

---

## 🏋️ Training Attempt

The model was initially trained on a **single book dataset** to test end-to-end training from scratch.

### ❗ Observations:

* Training from scratch with limited data did **not produce meaningful text generation**
* Model struggled to learn coherent language patterns
* Output quality was poor and inconsistent

👉 This highlights a key reality:

> Large language models require massive datasets and compute to train effectively

---

## 🔄 Using Pretrained Weights

To overcome this limitation, I integrated **pretrained GPT-2 weights from OpenAI** into my custom architecture.

### ✅ Result:

* Significant improvement in text generation
* Coherent and context-aware outputs
* Verified correctness of implementation

---

## 🎯 Key Learnings

* Building GPT-2 from scratch is feasible but **training is the real challenge**
* Data scale and compute are critical for language modeling
* Pretrained weights can validate architecture correctness
* Deep understanding of:

  * Attention mechanism
  * Transformer blocks
  * Autoregressive generation

---

## 🛠️ Tech Stack

* Python
* PyTorch
* NumPy

---

## ▶️ Run in Google Colab

You can also explore and run this project directly in Google Colab:

👉 https://colab.research.google.com/drive/1nzQhT6PZ52i4uDi-BChAB_vr_eBDTIOe

---

## 📈 Future Improvements

* Train on larger datasets
* Implement better tokenization pipeline
* Add fine-tuning support
* Optimize training performance

---

## 🙌 Conclusion

This project demonstrates both:

* The **implementation complexity** of GPT-2
* The **practical challenges of training LLMs from scratch**

---

## ⭐ If you find this useful

Give it a star and feel free to explore or contribute!