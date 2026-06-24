# 🤟 American Sign Language (ASL) Alphabet Recognition

A real-time American Sign Language (ASL) alphabet recognition system that uses Computer Vision and Deep Learning to identify hand gestures corresponding to letters A–Z. The project combines a Convolutional Neural Network (CNN) for classification with MediaPipe's hand-tracking capabilities to perform live gesture recognition through a webcam.

---

## 📌 Overview

This project was developed to demonstrate how Deep Learning and Computer Vision can be applied to sign language recognition. The system is trained on an ASL image dataset and performs real-time predictions by detecting a user's hand, preprocessing the gesture, and classifying it into one of the 26 alphabet classes.

---

## 🚀 Features

* Real-time ASL alphabet recognition using a webcam
* Hand detection and tracking with MediaPipe
* CNN-based gesture classification
* Recognition of all 26 English alphabet letters (A–Z)
* Automated data preprocessing pipeline
* Model training and evaluation workflow
* Live prediction overlay on video frames

---

## 🏗️ Project Workflow

### Stage 1: Data Preparation

The dataset preprocessing pipeline:

* Reads ASL image datasets organized into folders (A–Z)
* Loads images in grayscale using OpenCV
* Resizes images to **64 × 64**
* Normalizes pixel values to the range **[0, 1]**
* One-hot encodes labels for 26 classes
* Splits data into **80% training** and **20% testing**
* Saves processed datasets as NumPy files

Generated files:

```text
X_train.npy
X_test.npy
y_train.npy
y_test.npy
```

---

### Stage 2: CNN Model Architecture

The model consists of:

```text
Input (64×64×1)
        │
Conv2D (32) + ReLU
        │
MaxPooling
        │
Conv2D (64) + ReLU
        │
MaxPooling
        │
Conv2D (128) + ReLU
        │
MaxPooling
        │
Flatten
        │
Dense (128, ReLU)
        │
Dense (26, Softmax)
```

Training Configuration:

* Optimizer: Adam
* Loss Function: Categorical Crossentropy
* Output Classes: 26 (A–Z)

---

### Stage 3: Model Training

The training pipeline:

* Loads preprocessed NumPy datasets
* Trains the CNN model for 10 epochs
* Validates performance on the test set
* Saves the trained model as:

```text
asl_model.h5
```

---

### Stage 4: Real-Time Gesture Detection

The application performs live ASL recognition using a webcam:

1. Captures video frames using OpenCV
2. Detects hand landmarks using MediaPipe Hands
3. Extracts the hand bounding box
4. Crops and preprocesses the hand region
5. Resizes the image to 64 × 64
6. Performs CNN inference
7. Converts predictions into alphabet characters
8. Displays the detected letter and hand skeleton in real time

Example prediction:

```text
Prediction: G
```

---

## 🛠️ Tech Stack

| Technology         | Purpose                                            |
| ------------------ | -------------------------------------------------- |
| OpenCV             | Webcam capture, image preprocessing, visualization |
| MediaPipe          | Hand landmark detection and tracking               |
| TensorFlow / Keras | CNN model development and inference                |
| NumPy              | Array manipulation and data storage                |
| Scikit-learn       | Train-test splitting                               |
| Python             | Core application development                       |

---

## 📂 Project Structure

```text
ASL-Alphabet-Recognition/
│
├── data_preparation.py
├── model_training.py
├── train.py
├── real_time_detection.py
│
├── X_train.npy
├── X_test.npy
├── y_train.npy
├── y_test.npy
│
├── asl_model.h5
│
└── README.md
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone <repository-url>
cd ASL-Alphabet-Recognition
```

Install dependencies:

```bash
pip install tensorflow opencv-python mediapipe numpy scikit-learn
```

---

## ▶️ Usage

### 1. Prepare the Dataset

```bash
python data_preparation.py
```

### 2. Train the Model

```bash
python train.py
```

### 3. Start Real-Time Detection

```bash
python real_time_detection.py
```

The webcam window will open and display the predicted ASL alphabet letter in real time.

---

## 🎯 Learning Outcomes

This project demonstrates practical experience in:

* Deep Learning with Convolutional Neural Networks
* Computer Vision using OpenCV
* Real-time hand tracking with MediaPipe
* Image preprocessing pipelines
* Multi-class image classification
* Model deployment for live inference

---

## 🔮 Future Improvements

* Support for ASL words and sentences
* LSTM/Transformer-based sequence recognition
* Confidence score visualization
* Model quantization for edge devices
* Mobile deployment
* Enhanced dataset augmentation

---

## 👩‍💻 Author

**Lahari Kashibhatla**

Built as a Computer Vision and Deep Learning project for real-time sign language recognition.
