# ANN-Classification-and-Regression-PyTorch
 Implementation of Artificial Neural Networks (ANNs) using PyTorch for classification and regression. Includes Date Fruit Classification into 7 categories and Electrical Power Plant Energy Prediction using environmental features. Covers data preprocessing, feature scaling, neural network development, model training, and performance evaluation.


## Project Overview

This project demonstrates the implementation of Artificial Neural Networks (ANNs) using Python and PyTorch for classification and regression tasks.

It includes two practical applications:

1. **Date Fruit Classification:** Classifying date fruits into seven categories based on their physical and morphological features.
2. **Electrical Power Plant Energy Prediction:** Predicting electrical power output using environmental and operating conditions.

## Projects

### 1. Date Fruit Classification – ANN

**Objective:** Classify date fruits into seven categories using 34 numerical input features.

- Dataset: 898 observations and 35 columns.
- Data preprocessing and label encoding.
- Feature standardization using StandardScaler.
- ANN with two hidden layers (64 neurons each).
- ReLU activation, CrossEntropyLoss and Adam optimizer.
- Training: 100 epochs.

**Test Accuracy: 93.89%**

### 2. Electrical Power Plant Energy Prediction – ANN Regression

**Objective:** Predict electrical power output (PE) using four environmental features.

- Dataset: 9,568 observations and 5 columns.
- Input features: Ambient Temperature (AT), Exhaust Vacuum (V), Ambient Pressure (AP), Relative Humidity (RH).
- Data preprocessing and feature standardization.
- ANN with two hidden layers (6 neurons each).
- ReLU activation, MSE loss and Adam optimizer.
- Training: 100 epochs.
- Model evaluation using MSE and R-squared.

**Model Performance:**

| Metric | Result |
|---|---:|
| Training MSE | 19.51 |
| Testing MSE | 17.82 |
| R-squared | 0.9377 |

## Technologies Used

- Python
- PyTorch
- Pandas and NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Repository Structure

```text
ANN-Classification-and-Regression-PyTorch/
│
├── ANN_Classification.ipynb
├── ANN_Regression.ipynb
├── DateFruit_Dataset.csv
├── powerplant_data.csv
├── requirements.txt
└── README.md
```


## Key Learnings

- Implementing ANN models using PyTorch.
- Developing classification and regression neural networks.
- Data preprocessing and feature scaling.
- Working with PyTorch tensors and DataLoaders.
- Neural network training and optimization.
- Model evaluation using accuracy, MSE and R-squared.

## Author

**Pravin Ahire**

M.Sc. Statistics | Python | Machine Learning | Deep Learning

- GitHub: https://github.com/pravinahire11
- LinkedIn: https://www.linkedin.com/in/pravin-ahire-50a87127a/
