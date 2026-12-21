# Butterfly Image Classification Using AlexNet

## Overview

This project implements a deep learning system for butterfly image classification using PyTorch. It explores two different training approaches based on the AlexNet architecture:

- **Training from Scratch:** Training a custom AlexNet model with randomly initialized weights.
- **Transfer Learning:** Using a pretrained AlexNet model with ImageNet weights and adapting its classification layer to the butterfly dataset.

The main objective is to compare the performance and effectiveness of both approaches.

## Dataset

The project uses the [Butterfly Image Classification Dataset](https://www.kaggle.com/datasets/phucthaiv02/butterfly-image-classification) available on Kaggle.

- Selected classes: Top 10 butterfly species by image count.
- Image size: 224 × 224 pixels.
- Training set: 80%.
- Validation set: 20%.
- Stratified splitting with a random state of 42.

## Project Workflow

1. Dataset collection and exploration.
2. Image preprocessing and normalization.
3. Dataset splitting and DataLoader creation.
4. Model implementation.
5. Model training and validation.
6. Performance evaluation.
7. Sample predictions.
8. Model saving.

## Model Architecture

AlexNet is a convolutional neural network designed for image classification.

Its main components include:

- 5 convolutional layers.
- ReLU activation functions.
- Max pooling layers.
- 3 fully connected layers.
- Dropout for regularization.
- Output layer with 10 classes.

### Training from Scratch

The model is implemented using PyTorch and trained with randomly initialized weights. All model parameters are trainable.

### Transfer Learning

A pretrained AlexNet model is loaded from Torchvision using ImageNet weights.

- Pretrained parameters are frozen.
- The final classification layer is replaced with a new layer containing 10 output neurons.
- Only the new classification layer is trained.

## Training Configuration

| Parameter | From Scratch | Transfer Learning |
|---|---|---|
| Architecture | Custom AlexNet | Pretrained AlexNet |
| Initial Weights | Random | ImageNet |
| Input Size | 224 × 224 | 224 × 224 |
| Batch Size | 32 | 32 |
| Epochs | 30 | 30 |
| Optimizer | Adam | Adam |
| Learning Rate | 0.0003 | 0.001 |
| Loss Function | Cross Entropy | Cross Entropy |
| Trainable Layers | All Layers | Final Layer |

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Training and validation loss
- Confusion matrix

## Results

| Model | Validation Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| AlexNet From Scratch | TBD | TBD | TBD | TBD |
| AlexNet Transfer Learning | TBD | TBD | TBD | TBD |

Results will be updated after completing the experiments.

## Technologies and Libraries

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Pillow
- KaggleHub
- Jupyter Notebook

## Installation

Install the required dependencies:

```bash
pip install torch torchvision numpy pandas matplotlib seaborn scikit-learn pillow kagglehub jupyter
```

## Usage

1. Clone or download the repository.
2. Install the required dependencies.
3. Open the desired Jupyter Notebook.
4. Run all cells in sequential order.
5. Evaluate the model and visualize its predictions.

The dataset is automatically downloaded using KaggleHub.

GPU acceleration is recommended for faster training.

## Project Structure

```text
Butterfly-Image-Classification/
│
├── Butterfly_Image_Classification.ipynb
├── AlexNet_Transfer_Learning.ipynb
├── README.md
└── requirements.txt
```

## Future Improvements

- Fine-tune pretrained layers.
- Apply data augmentation techniques.
- Experiment with different optimization algorithms.
- Compare AlexNet with VGG, GoogLeNet, and ResNet.
- Evaluate the models on an independent test set.
- Deploy the trained model as an interactive web application.

## References

- [AlexNet Research Paper](https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks)
- [PyTorch Documentation](https://pytorch.org/docs/stable/)
- [Torchvision Models](https://pytorch.org/vision/stable/models.html)
- [Butterfly Classification Dataset](https://www.kaggle.com/datasets/phucthaiv02/butterfly-image-classification)
