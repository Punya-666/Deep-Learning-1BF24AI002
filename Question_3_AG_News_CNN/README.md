
# AG News Text Classification Using Multi-Kernel 1D CNN

## Project Description

This project implements text classification using the
AG News dataset and PyTorch.

## Dataset

AG News contains four categories:

- World
- Sports
- Business
- Sci/Tech

Training samples: 120,000
Testing samples: 7,600

## Models Implemented

1. Mean-Pooled Embedding Baseline
2. Multi-Kernel 1D CNN
3. Multi-Kernel CNN with Gated Convolution

## Student-Designed Extension

Gated convolution is implemented using parallel
feature and gate convolution branches.

The gated representation is calculated using:

Gated Features = tanh(Feature) * sigmoid(Gate)

## Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Ablation Study

The three architectures are compared to evaluate
the contribution of multi-kernel convolution
and gated convolution.

## Results

See the results folder for:

- Model comparison
- Accuracy comparison
- Training curves
- Confusion matrices
- Classification reports
- Experimental conclusion

## Technologies Used

- Python
- PyTorch
- Hugging Face Datasets
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn

## How to Run

Open AG_News_CNN_Classification.ipynb in
Google Colab or Jupyter Notebook and execute
the notebook cells in order.
