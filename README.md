# 🚦 Traffic Sign Recognition

## 📌 Project Overview

This project focuses on **classifying traffic signs** using deep learning models. The task is based on the **GTSRB (German Traffic Sign Recognition Benchmark)** dataset.
We build and evaluate two approaches:

1. A **Custom CNN model**
2. A **Transfer Learning model (MobileNetV2)**

The models are trained on labeled traffic sign images and evaluated using accuracy, confusion matrix, and ROC curves.

---

## 📂 Dataset

* **Source:** [GTSRB Dataset on Kaggle](https://www.kaggle.com/datasets)
* **Structure:**

  * `train/` → contains training images organized by class (0–42)
  * `test/` → contains test images for evaluation
* **Number of Classes:** 43

---

## ⚙️ Preprocessing

* Images resized to **32x32**
* Normalization applied (`rescale=1./255`)
* **Data Augmentation** for training (rotation, shifts, zoom)
* Train/validation split (80/20)

---

## 🏗️ Models

### 1. Custom CNN

* Conv2D + MaxPooling2D layers
* Batch Normalization
* Dense layers with Dropout
* Softmax output for multiclass classification

### 2. MobileNetV2 (Transfer Learning)

* Pre-trained MobileNetV2 (ImageNet weights)
* Global Average Pooling
* Dense layers + Dropout
* Fine-tuned classifier head

---

## 📊 Evaluation Metrics

Both models are evaluated on the **test dataset** using:

* ✅ Accuracy
* ✅ Confusion Matrix (Heatmap)
* ✅ Classification Report (Precision, Recall, F1-score)
* ✅ ROC Curve (macro-average AUC for multi-class)

---

## 🔎 Results

* **Custom CNN**: Provides a strong baseline with competitive accuracy.
* **MobileNetV2**: Achieves higher accuracy due to transfer learning and pre-trained features.
* Data augmentation improved model robustness and reduced overfitting.

---

## 🚀 Tools & Libraries

* Python
* TensorFlow / Keras
* NumPy, Pandas
* Matplotlib, Seaborn
* Scikit-learn

---

## 📈 Future Improvements

* Fine-tune more layers of MobileNetV2 for better accuracy
* Try other pre-trained models (ResNet, EfficientNet)
* Add model checkpointing and early stopping for optimized training
* Deploy the best model as a web app for real-time traffic sign recognition

---

## 👨‍💻 Author

**Mohamed Hussien Mansour**
