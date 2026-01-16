# 🧠 Handwritten Digit Classification using Neural Networks (TensorFlow)

This project implements a simple yet powerful Neural Network to classify handwritten digits using the **MNIST dataset**.  
It is built with **TensorFlow (Keras)** and achieves an accuracy of **97.26%** on the test dataset after just **5 epochs** of training.

> Pretty decent performance for such a lightweight model.

---

## 📌 Project Overview

- Dataset: MNIST (60,000 training images, 10,000 test images)
- Image size: 28 × 28 grayscale
- Model type: Fully Connected Neural Network (Dense layers)
- Framework: TensorFlow / Keras
- Accuracy: **97.26%**
- Training epochs: 5

---

## 📂 Project Setup

```bash
# Create project folder
mkdir digit-classification-nn
cd digit-classification-nn

# Create virtual environment
python3 -m venv venv

# Activate virtual environment (Windows)
venv\Scripts\activate

# Install dependencies
pip install jupyter tensorflow numpy matplotlib

# Launch Jupyter Notebook
jupyter notebook
