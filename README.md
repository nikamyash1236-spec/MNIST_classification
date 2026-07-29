# MNIST_classification
# MNIST Digit Classification using Neural Networks

## 📌 Project Overview

This project implements a **Handwritten Digit Recognition System** using a **Neural Network** built with **TensorFlow** and **Keras**. The model is trained on the **MNIST dataset**, a benchmark dataset containing thousands of handwritten digit images. The system learns to recognize digits from **0 to 9** with high accuracy.

This project was developed as part of my internship at **Naviotech Solution Pvt. Ltd.** to demonstrate the practical implementation of Deep Learning for image classification.

---

## 🎯 Objectives

- Build a Neural Network for handwritten digit recognition.
- Train the model using the MNIST dataset.
- Preprocess image data through normalization.
- Evaluate the model using test data.
- Achieve high prediction accuracy.
- Understand the fundamentals of Deep Learning and Neural Networks.

---

## 🧠 About the MNIST Dataset

The MNIST dataset is one of the most widely used datasets for image classification.

- **Total Images:** 70,000
- **Training Images:** 60,000
- **Testing Images:** 10,000
- **Image Size:** 28 × 28 pixels
- **Image Type:** Grayscale
- **Classes:** 10 (Digits 0–9)

Each image represents a handwritten digit and is labeled with its corresponding numeric value.

---

## 🛠️ Technologies Used

- Python 3
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Google Colab / Jupyter Notebook

---

## 📂 Project Structure

```
Project/
│── mnist_digit_classification.ipynb
│── README.md
│── MNIST_Project_Report.docx
│── MNIST_Presentation.pptx
│── screenshots/
│     ├── dataset_shape.png
│     ├── sample_digit.png
│     ├── training_output.png
│     ├── accuracy_graph.png
│     ├── loss_graph.png
│     └── prediction.png
```

---

## ⚙️ Model Architecture

The Neural Network consists of the following layers:

1. **Flatten Layer**
   - Converts the 28 × 28 image into a one-dimensional vector.

2. **Hidden Dense Layer**
   - 128 neurons
   - ReLU activation function

3. **Output Layer**
   - 10 neurons
   - Softmax activation function

---

## 🔄 Workflow

1. Import required libraries.
2. Load the MNIST dataset.
3. Visualize sample images.
4. Normalize pixel values.
5. Build the Neural Network.
6. Compile the model.
7. Train the model.
8. Evaluate the model.
9. Predict handwritten digits.
10. Display results and accuracy.

---

## 🚀 Installation

Clone this repository:

```bash
git clone https://github.com/your-username/Project.git
```

Move to the project directory:

```bash
cd Project
```

Install the required libraries:

```bash
pip install tensorflow numpy matplotlib
```

---

## ▶️ Running the Project

Run the Jupyter Notebook:

```bash
jupyter notebook mnist_digit_classification.ipynb
```

or open the notebook in **Google Colab** and execute all cells.

---

## 📊 Results

The trained Neural Network achieved approximately:

- **Training Accuracy:** ~98%
- **Testing Accuracy:** ~97–98%

The model successfully recognizes handwritten digits with high accuracy.

---

## 📈 Output

The project provides:

- Sample handwritten digit visualization
- Training progress
- Accuracy graph
- Loss graph
- Predicted digit
- Actual vs Predicted comparison

---

## 💡 Applications

- Optical Character Recognition (OCR)
- Bank cheque processing
- Postal code recognition
- Handwritten form digitization
- Educational software
- Automated document processing
- Mobile handwriting recognition

---

## ✅ Advantages

- High prediction accuracy
- Easy to understand and implement
- Fast training using TensorFlow
- Beginner-friendly Deep Learning project
- Efficient handwritten digit classification

---

## ⚠️ Limitations

- Recognizes only digits (0–9)
- Does not classify alphabets or symbols
- Performance may decrease on noisy images
- Simple Neural Network; CNNs can achieve even higher accuracy

---

## 🔮 Future Scope

- Implement Convolutional Neural Networks (CNNs)
- Improve accuracy further
- Recognize handwritten alphabets
- Deploy as a web application using Flask or Streamlit
- Develop a mobile application for real-time digit recognition
- Train on larger and more diverse datasets

---

## 📚 References

- TensorFlow Documentation: https://www.tensorflow.org/
- Keras Documentation: https://keras.io/
- NumPy Documentation: https://numpy.org/
- Matplotlib Documentation: https://matplotlib.org/
- Python Documentation: https://docs.python.org/3/
- MNIST Dataset: http://yann.lecun.com/exdb/mnist/

---

## 👨‍💻 Author

**Your Name**

Computer Engineering Student

Internship Project

**Naviotech Solution Pvt. Ltd.**

---

## 📜 License

This project is created for educational and internship purposes.
