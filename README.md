# 🔢 Handwritten Digit Recognizer — CNN on MNIST

A Convolutional Neural Network (CNN) trained on the MNIST dataset to classify handwritten digits (0–9) with high accuracy.

## 📌 Project Overview

This project builds a deep CNN model using TensorFlow/Keras to recognize handwritten digits. It includes data augmentation, batch normalization, dropout regularization, and visual evaluation using confusion matrices and sample predictions.

## 🗂️ Project Structure

```
Handwritten_Digit_Recognizer/
│
├── Handwritten_Digit_Recognizer_CNN.ipynb   # Main notebook
└── README.md
```

## 🧠 Model Architecture

| Layer | Details |
|---|---|
| Conv2D + BN | 32 filters, 3×3, ReLU |
| Conv2D | 32 filters, 3×3, ReLU |
| MaxPooling + Dropout | Pool 2×2, Drop 0.25 |
| Conv2D + BN | 64 filters, 3×3, ReLU |
| Conv2D | 64 filters, 3×3, ReLU |
| MaxPooling + Dropout | Pool 2×2, Drop 0.25 |
| Dense | 256 units, ReLU |
| Output | 10 units, Softmax |

## 📊 Results

- **Test Accuracy:** ~99%
- **Dataset:** MNIST (60,000 train / 10,000 test)
- **Classes:** Digits 0–9

## ⚙️ Tech Stack

- Python 3.x
- TensorFlow / Keras
- NumPy, Matplotlib, Seaborn
- Scikit-learn

## 🚀 How to Run

**Option 1 — Google Colab (Recommended)**
1. Upload the `.ipynb` file to [Google Colab](https://colab.research.google.com)
2. Click **Runtime → Run All**
3. Dataset downloads automatically via `tf.keras.datasets.mnist`

**Option 2 — Local**
```bash
pip install tensorflow scikit-learn matplotlib seaborn
jupyter notebook Handwritten_Digit_Recognizer_CNN.ipynb
```

> ✅ No manual data download required — MNIST loads automatically.

## 📈 Notebook Sections

1. Load & Preprocess Data
2. Visualize Sample Images
3. Build CNN Model
4. Train with Data Augmentation
5. Training Curves (Accuracy & Loss)
6. Evaluate (Classification Report)
7. Confusion Matrix
8. Sample Predictions
9. Save Model (`.h5`)

## 👤 Author

**Pritam Kumar**  
B.Tech Electrical Engineering, NIT Hamirpur  
GitHub: [github.com/pritam1952](https://github.com/pritam1952)
