# Neural Networks with PyTorch

## Overview

A PyTorch-based machine learning project exploring six Fully Connected Neural Network configurations for image classification using the Fashion-MNIST dataset. The objective is to investigate the effects of different network architectures, activation functions, regularization techniques, and optimization settings on classification performance.

## Methodology

- Design and implementation of six Fully Connected Neural Network configurations with varying depths and hidden-layer dimensions.
- Exploration of ReLU and Sigmoid activation functions across different network configurations.
- Application of Dropout and Batch Normalization to investigate their effects on model training.
- Experimentation with different optimizers and hyperparameters, including learning rates and batch sizes.
- Model training and validation using an 80/20 split of the Fashion-MNIST training dataset, followed by evaluation on the separate test dataset.

## Usage

Run `python main.py` to train the selected network configuration and generate `test_y`, containing the predicted class labels for the samples in `test_x`. The Fashion-MNIST dataset is downloaded automatically if it is not already available.
