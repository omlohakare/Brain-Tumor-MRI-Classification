# 🧠 Brain Tumor MRI Classification using Transfer Learning

A Deep Learning project for classifying Brain MRI images into four
categories using **MobileNetV2 Transfer Learning** and
**TensorFlow/Keras**.

------------------------------------------------------------------------

## 📌 Project Overview

Brain tumors are among the most serious neurological disorders. Early
and accurate diagnosis is essential for effective treatment.

This project uses a pretrained **MobileNetV2** Convolutional Neural
Network (CNN) to classify MRI brain scans into four classes:

-   🧠 Glioma
-   🧠 Meningioma
-   ✅ No Tumor
-   🧠 Pituitary Tumor

------------------------------------------------------------------------

## 🎯 Objectives

-   Classify MRI images into four tumor categories.
-   Apply image preprocessing and data augmentation.
-   Use Transfer Learning with MobileNetV2.
-   Evaluate model performance using medical metrics.
-   Save the trained model for future predictions.

------------------------------------------------------------------------

## 📂 Dataset

**Dataset:** Brain Tumor MRI Dataset

**Source:**\
https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset

------------------------------------------------------------------------

## 🛠 Tech Stack

-   Python
-   TensorFlow
-   Keras
-   MobileNetV2
-   NumPy
-   Pandas
-   OpenCV
-   Matplotlib
-   Seaborn
-   Scikit-learn
-   Jupyter Notebook

------------------------------------------------------------------------

## 🏗 Project Workflow

``` text
MRI Images
      │
      ▼
Image Preprocessing
(Resize + Normalize + Augmentation)
      │
      ▼
MobileNetV2 (Transfer Learning)
      │
      ▼
Global Average Pooling
      │
      ▼
Dense Layers
      │
      ▼
Softmax Classifier
      │
      ▼
Prediction
```

------------------------------------------------------------------------

## ⚙ Image Preprocessing

-   Resize images to **224 × 224**
-   Normalize pixel values
-   Rotation
-   Zoom
-   Horizontal Flip

------------------------------------------------------------------------

## 🧠 Model Architecture

-   MobileNetV2 (ImageNet Weights)
-   Frozen Base Layers
-   GlobalAveragePooling2D
-   Dropout (0.3)
-   Dense (128, ReLU)
-   Dropout (0.3)
-   Dense (4, Softmax)

------------------------------------------------------------------------

## ⚙ Training Configuration

  Parameter       Value
  --------------- ----------------------------
  Optimizer       Adam
  Loss Function   Categorical Crossentropy
  Batch Size      32
  Image Size      224 × 224
  Epochs          10 (EarlyStopping Applied)

------------------------------------------------------------------------

## 📊 Model Performance

  Metric                Value
  --------------------- ------------
  Training Accuracy     **87.95%**
  Validation Accuracy   **82.19%**
  Training Loss         **0.309**
  Validation Loss       **0.525**

------------------------------------------------------------------------

## 📈 Evaluation Metrics

-   Accuracy
-   Precision
-   Recall
-   F1-Score
-   Confusion Matrix

------------------------------------------------------------------------

## 📁 Project Structure

``` text
Brain-Tumor-MRI-Classification/
├── notebooks/
├── models/
├── outputs/
├── Brain_Tumor_MRI_Classification_Report.pdf
├── README.md
└── requirements.txt
```

------------------------------------------------------------------------

## 🚀 How to Run

1.  Install dependencies

``` bash
pip install -r requirements.txt
```

2.  Download the dataset from Kaggle.

3.  Run the Jupyter Notebook.

------------------------------------------------------------------------

## 📌 Future Improvements

-   Fine-tune MobileNetV2
-   Add ROC-AUC Curve
-   Deploy using Streamlit
-   Improve accuracy with hyperparameter tuning

------------------------------------------------------------------------

## 👨‍💻 Author

**Om Lohakare**
