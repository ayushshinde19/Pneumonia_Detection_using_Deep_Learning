# Pneumonia Detection using Deep Learning (VGG16)

This project implements a Convolutional Neural Network (CNN) to automate the detection of Pneumonia from chest X-ray images. It leverages **Transfer Learning** using the pre-trained **VGG16** model to achieve high accuracy with a relatively small dataset.

## 🚀 Overview
- **Architecture:** VGG16 (Pre-trained on ImageNet).
- **Input Size:** 224x224 RGB images.
- **Optimizer:** Adam.
- **Loss Function:** Categorical Crossentropy.
- **Classes:** Normal and Pneumonia.

## 📂 Project Structure
- `Pneumonia_Detection_using_Deep_Learning.ipynb`: The complete pipeline from data preprocessing to model saving.
- `our_model.h5`: The saved weights of the final trained model.
- `requirements.txt`: List of Python dependencies.

## 🛠️ Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/ayushshinde19/Pneumonia_Detection_using_Deep_Learning.git](https://github.com/ayushshinde19/Pneumonia_Detection_using_Deep_Learning.git)
   cd YOUR_REPO_NAME