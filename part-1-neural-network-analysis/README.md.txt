# Part 1 - Neural Network Fundamentals and Training Behavior Analysis

## Objective
The objective of this project is to build and analyze a neural network model for customer churn prediction using deep learning techniques.

## Dataset
Dataset used: Customer Churn Dataset

Source:
https://drive.google.com/drive/folders/1akV6po4Nrgkc3yQrJkzA6cJlV-wBvUYs?usp=sharing

## Technologies Used
- Python
- Pandas
- NumPy
- TensorFlow/Keras
- Scikit-learn
- Matplotlib
- Seaborn

## Dataset Understanding
The dataset contains customer-related information such as:
- Age
- Monthly charges
- Contract type
- Payment method
- Customer region

Target variable:
- churn
- 0 = No Churn
- 1 = Churn

## Data Preprocessing
The following preprocessing steps were performed:
- Missing value handling
- Label encoding for categorical variables
- Feature scaling using StandardScaler
- Train-test split

## Neural Network Architecture
The neural network contains:
- Input layer
- Hidden layers with ReLU activation
- Output layer with Sigmoid activation

Loss Function:
- Binary Crossentropy

Optimizer:
- Adam

## Model Evaluation
Evaluation metrics used:
- Accuracy
- Confusion Matrix
- Classification Report

## Hyperparameter Experimentation
Different experiments were conducted by changing:
- Number of hidden layers
- Number of neurons
- Learning rate
- Epochs
- Batch size

Results are available in:
results/model_comparison_table.csv

## Key Learnings
- Neural networks learn through forward propagation and backpropagation.
- Weights and biases are updated to minimize loss.
- Activation functions help the model learn complex patterns.
- Proper learning rate selection is important.

## Conclusion
The neural network successfully predicted customer churn with good accuracy and demonstrated the effectiveness of deep learning for binary classification problems.