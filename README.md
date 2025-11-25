# 🖼️ CNN Image Classification with Transfer Learning
### June 2024 – July 2024
### Tools: 
- Python: PyTorch, scikit-learn, Google Colab
### 👨‍💻 Authors: 
- Jonathan Eduardo Castilla Zamora
- Manuel Alejandro Ortiz Cuapio

---

## 🧭 Overview
This project implements Deep Convolutional Neural Networks (CNNs) to classify images into two categories: 'cats' and 'dogs'. 

Addressing the challenge of training deep learning models with a limited dataset (1000 images), the project leverages **Transfer Learning**. We implemented and compared two major architectures, **AlexNet** and **ResNet18**, pre-trained on the ImageNet dataset. The goal was to overcome the high computational cost and data requirements of training from scratch by fine-tuning these robust models for a specific binary classification task.

---

## 🧠 Features
- **Transfer Learning Implementation**:
  - Utilized models pre-trained on ImageNet (14 million+ images).
  - **Strategy A:** Fine-tuning the specific model head (freezing convolutional base).
  - **Strategy B:** Fine-tuning the entire convolutional network.
- **Model Comparison**:
  - **AlexNet**: Classic architecture with 5 convolutional layers.
  - **ResNet18**: Residual network with 18 weighted layers and skip connections to solve vanishing gradient problems.
- **Performance Optimization**:
  - Implemented in **PyTorch** using Google Colab GPUs for accelerated training.
  - Data augmentation and normalization techniques (Resize to 224x224, Tensor conversion).
- **Visualization**:
  - Real-time plotting of Training vs. Validation Loss/Accuracy.
  - Visual prediction output with color-coded labels (Blue = Correct, Red = Incorrect).

---

## ⚙️ Methodology & How it Works
1. **Data Preprocessing**: Images are resized to 224x224, converted to tensors, and normalized (mean=[0.485, ...], std=[0.229, ...]) to match ImageNet statistics.
2. **Model Adaptation**:
   - The final fully connected layer (FC) of the pre-trained model is replaced to output 2 classes instead of 1000.
3. **Training Process**:
   - **Criterion:** CrossEntropyLoss.
   - **Optimizer:** Stochastic Gradient Descent (SGD) with momentum.
   - **Scheduler:** Learning rate decay.
4. **Evaluation**: The model is evaluated on a validation set to monitor overfitting and convergence.

---

## 📊 Results & Performance
The project compared training from scratch versus transfer learning strategies.

- **Best Performance:** ResNet18 (Fine-tuning classifier head only).
  - **Validation Accuracy:** **94.44%**
  - **Validation Loss:** ~0.25
  - Demonstrated high stability and fast convergence (within 5 epochs).

- **Comparison Baseline:** ResNet18 (Training from scratch).
  - **Validation Accuracy:** ~62.22%
  - Suffered from instability and lower accuracy due to the small dataset size.

- **AlexNet Performance:**
  - Achieved solid results (>80% accuracy) quickly but was outperformed by the residual architecture of ResNet18.

---

## 🛣️ Example Outputs
The system outputs prediction visualizations on the test set:

- **Correct Classifications**:
  - Input: Image of a Golden Retriever ➝ Prediction: **Dog** (Label in Blue)
  - Input: Image of a Sphinx Cat ➝ Prediction: **Cat** (Label in Blue)

- **Error Analysis**:
  - In rare cases, complex backgrounds or ambiguous features led to misclassification (Label in Red).

---

## 📘 Documentation
Includes full academic PDF report: *documentation.pdf*.
The report details the mathematical foundations of convolutions, pooling, and residual blocks, as well as the complete training logs.

---

## 📚 References
Key sources include:
- Krizhevsky, Sutskever & Hinton — *ImageNet Classification with Deep Convolutional Neural Networks* (AlexNet)
- He, Zhang, Ren & Sun — *Deep Residual Learning for Image Recognition* (ResNet)
- PyTorch Documentation — *Transfer Learning Tutorial*
- Official ImageNet Database

---

## © License
Academic and personal use permitted.