# Bank Customer Churn Prediction using ANN

## Objective
The objective of this project is to predict whether a customer will leave the bank using an Artificial Neural Network (ANN).

## Dataset
- Dataset: Bank Customer Churn Prediction
- Features: 11
- Target: churn

## Data Preprocessing
- Loaded the dataset using Pandas.
- Checked for missing and duplicate values.
- Encoded categorical features (country and gender) using LabelEncoder.
- Removed customer_id because it is only an identifier.
- Scaled numerical features using StandardScaler.
- Split the data into 80% training and 20% testing.

## ANN Model
- Hidden Layer 1: 64 neurons (ReLU)
- Hidden Layer 2: 32 neurons (ReLU)
- Output Layer: 1 neuron (Sigmoid)

## Model Compilation
- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Metric: Accuracy

## Training
- Epochs: 30
- Batch Size: 32
- Validation Split: 20%

## Evaluation
- Evaluated the model using the test dataset.
- Performance was measured using Accuracy, Confusion Matrix, and Classification Report.

## Results
- The ANN model successfully learned patterns from the customer data.
- Feature scaling improved model performance.
- The trained model and prediction results were saved for future use.
