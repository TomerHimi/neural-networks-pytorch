# Neural Networks with PyTorch

## Overview

A PyTorch-based project exploring six Fully Connected Neural Network configurations for image classification using the Fashion-MNIST dataset. The objective is to investigate the effects of different network architectures, activation functions, regularization techniques, and optimization settings on classification performance.

## Methodology

- Implementation of six Fully Connected Neural Network architectures (A–F) with varying depths and hidden-layer dimensions.
- Exploration of ReLU and Sigmoid activation functions across different network configurations.
- Application of Dropout and Batch Normalization techniques.
- Configuration of training hyperparameters, including optimizer, learning rate, and batch size.
- Training using an 80/20 split of the Fashion-MNIST training dataset, followed by evaluation on the official test set and generation of predictions for the provided test data.

## Usage

Run `python main.py` to train the selected network configuration and generate `test_y`, containing the predicted class labels for the samples in `test_x`.
