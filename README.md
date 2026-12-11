# Breast Cancer Classification with PyTorch

## Overview

This project implements a **binary classification neural network using PyTorch** to predict breast cancer outcomes based on diagnostic features.

The goal is to understand the fundamentals of deep learning by building, training, and evaluating a fully connected neural network.

## Technologies Used

- Python
- PyTorch
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook

## Neural Network Architecture

The project uses a fully connected neural network with the following architecture:

```text
Input Layer:       30 features
       |
Hidden Layer 1:   64 neurons (ReLU)
       |
Hidden Layer 2:   32 neurons (ReLU)
       |
Output Layer:      1 neuron (Sigmoid)
```

The sigmoid activation function produces a probability between 0 and 1 for binary classification.

## Model Configuration

- **Loss Function:** Binary Cross-Entropy (`nn.BCELoss`)
- **Optimizer:** Adam
- **Learning Rate:** 0.001
- **Training Epochs:** 20
- **Classification Threshold:** 0.5

## Training Process

The model is trained using mini-batches and backpropagation.

Each training iteration follows these steps:

1. Clear previous gradients.
2. Generate predictions.
3. Calculate the loss.
4. Perform backpropagation.
5. Update model parameters using the Adam optimizer.

## Evaluation

After training, the model is evaluated on a separate test dataset.

The evaluation process calculates:

- **Test Loss:** Measures prediction error.
- **Accuracy:** Measures the proportion of correctly classified samples.

The model uses a threshold of 0.5 to convert predicted probabilities into binary class predictions.

## Key Concepts Practiced

- Building neural networks with `torch.nn.Module`
- Defining layers with `nn.Linear`
- Activation functions: ReLU and Sigmoid
- Binary Cross-Entropy Loss
- Adam optimization
- Forward propagation and backpropagation
- Gradient management with `torch.no_grad()`
- Training and evaluation modes
- Model performance evaluation

## Project Structure

```text
breast-cancer-classification-pytorch/
│
├── notebook.ipynb
├── README.md
└── requirements.txt
```

*The structure above is a suggested layout; adjust the filenames to match your repository.*

## Running the Project

1. Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/breast-cancer-classification-pytorch.git
```

2. Navigate to the project directory:

```bash
cd breast-cancer-classification-pytorch
```

3. Install the dependencies:

```bash
pip install torch numpy pandas scikit-learn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the notebook and run the cells.

## Learning Objective

This project is part of my journey in learning Python, machine learning, and deep learning. It focuses on understanding how neural networks learn from data and how PyTorch can be used to implement a complete binary classification workflow.

---

**Note:** This is an educational machine learning project, not a medical diagnostic tool.