# ✍️ Handwritten Character Recognition - CodeAlpha Internship

## 📝 Objective
This repository contains the completion of **Task 3** for the Machine Learning Internship at **CodeAlpha**. The objective of this project is to build a Deep Learning model capable of accurately identifying and classifying handwritten characters (digits) using image processing techniques.

## 🧠 Approach & Architecture
To solve this computer vision problem, I implemented a **Convolutional Neural Network (CNN)**, which is highly effective for image classification tasks. 

**Key steps in the pipeline:**
1. **Data Preprocessing:** Loaded the image data, normalized pixel values (scaling between 0 and 1) to speed up convergence, and reshaped the matrices to fit the CNN input requirements (adding the channel dimension for grayscale).
2. **Model Construction:** Designed a Sequential model in Keras featuring:
   - Multiple `Conv2D` layers to extract visual features (edges, curves).
   - `MaxPooling2D` layers to reduce spatial dimensions and computational load.
   - A `Flatten` layer followed by a `Dense` hidden layer for final feature aggregation.
   - A `Softmax` output layer to output the probability distribution across the 10 digit classes (0-9).
3. **Training & Optimization:** Compiled the model using the `adam` optimizer and `sparse_categorical_crossentropy` loss function.
4. **Evaluation:** Validated the model's accuracy on unseen test data, achieving high precision, and visualized the learning curve to monitor for overfitting.

## 🛠️ Technologies & Libraries Used
* **Language:** Python
* **Deep Learning Framework:** TensorFlow / Keras
* **Data Manipulation & Math:** NumPy
* **Data Visualization:** Matplotlib

## 📈 Dataset
The model was trained and evaluated using the classic **MNIST dataset**, which consists of 60,000 training images and 10,000 testing images of handwritten digits (0-9), each formatted as a 28x28 pixel bounding box.

## 🚀 How to Run
The entire workflow, from data loading to model evaluation, is contained within the Jupyter Notebook provided in this repository. It is highly recommended to run this notebook in an environment with GPU acceleration (such as Google Colab) to replicate the fast training times.

---
*Developed by Oubirou Anouar*
