# 🤟 LSA16 Sign Language Recognition Using Deep Learning

## 📌 Project Overview

LSA16 Sign Language Recognition is an AI-based computer vision project that recognizes hand gestures using Deep Learning techniques.

The system classifies handshape images into 16 categories using Convolutional Neural Networks (CNN) and MobileNetV2 Transfer Learning.

The main objective is to develop an intelligent hand gesture recognition system that can identify sign language handshapes from input images.

## 🎯 Objectives

- Recognize sign language hand gestures from images.
- Implement CNN-based image classification.
- Improve feature extraction using MobileNetV2.
- Apply Transfer Learning and Fine-Tuning.
- Evaluate model performance using accuracy and loss.
- Visualize classification performance using a confusion matrix.
- Explain model predictions using Grad-CAM.

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- CNN
- MobileNetV2
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 📂 Dataset

**Dataset:** LSA16 – Argentinian Sign Language Handshape Dataset

- Approximately 800 labelled images.
- 16 handshape classes.
- Image-based classification.
- Subject-independent training and validation split.

Dataset Source:
https://facundoq.github.io/datasets/lsa16/

Note: This project recognizes 16 Argentinian Sign Language handshapes. It is not an American Sign Language A–Z alphabet recognition system.

## 🧠 Deep Learning Models

### 1. Custom CNN
A Convolutional Neural Network is implemented as a baseline model for handshape classification.

### 2. MobileNetV2
A pretrained MobileNetV2 model is used for transfer learning and improved feature extraction.

### 3. Fine-Tuning
Selected deeper layers of MobileNetV2 are unfrozen and trained with a lower learning rate.

## ⚙️ Project Workflow

1. Dataset collection and loading.
2. Image preprocessing and resizing.
3. Label extraction.
4. Subject-independent dataset splitting.
5. Data augmentation.
6. Custom CNN model training.
7. MobileNetV2 transfer learning.
8. Fine-tuning.
9. Model evaluation.
10. Handshape prediction.
11. Grad-CAM visualization.

## 📊 Evaluation Metrics

The models are evaluated using:

- Training Accuracy
- Validation Accuracy
- Training and Validation Loss
- Precision
- Recall
- F1-Score
- Confusion Matrix

Actual performance metrics will be added after model training.

## 🚀 How to Run

1. Download or clone this repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Open Google Colab.

https://colab.research.google.com/

3. Upload the notebook:

`LSA16_Sign_Language_Recognition_Advanced.ipynb`

4. Upload and extract the LSA16 dataset if it is not already available in the Colab runtime.

5. Run the notebook cells sequentially.

6. Train the models and evaluate the results.

## 🔮 Future Enhancements

- Real-time hand gesture recognition using a webcam.
- MediaPipe-based hand detection.
- Dynamic sign recognition using CNN-LSTM.
- Speech output for recognized gestures.
- Web-based sign language recognition application.
- Support for additional sign language datasets.

## 👩‍💻 Author

**J. Muneeswari**

B.Tech – Artificial Intelligence and Data Science

Ramco Institute of Technology

## 📄 License

The LSA16 dataset is distributed under CC BY-NC-SA 4.0. Please follow the original dataset's attribution and non-commercial share-alike conditions. This repository's code is provided for educational and research purposes; check individual dependency licenses before reuse.
