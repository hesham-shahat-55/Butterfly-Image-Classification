# Butterfly Image Classification Using AlexNet

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-Deep%20Learning-blue)
![Accuracy](https://img.shields.io/badge/Best%20Accuracy-95.59%25-brightgreen)

## Overview

A deep learning project for butterfly image classification using AlexNet and PyTorch. The project compares two training approaches:

- **Training from Scratch:** Implementing and training a custom AlexNet architecture with randomly initialized weights.
- **Transfer Learning:** Adapting a pretrained AlexNet model using ImageNet weights.

The objective is to investigate the effectiveness of pretrained models compared with training from scratch on a relatively small image classification dataset.

## Dataset

The project uses the [Butterfly Image Classification Dataset](https://www.kaggle.com/datasets/phucthaiv02/butterfly-image-classification) from Kaggle.

| Property | Value |
|---|---|
| Total Images | 1,016 |
| Number of Classes | 10 |
| Training Images | 812 |
| Validation Images | 204 |
| Image Size | 224 × 224 × 3 |
| Training Split | 80% |
| Validation Split | 20% |
| Random State | 42 |

The ten most frequent butterfly classes were selected from the original dataset. Stratified splitting was applied to preserve class distribution.

### Butterfly Classes

- Atala
- Banded Orange Heliconian
- Brown Siproeta
- Crecent
- Milberts Tortoiseshell
- Mourning Cloak
- Orange Tip
- Red Cracker
- Scarce Swallow
- Sleepy Orange

## Methodology

### Data Preprocessing

- Image resizing.
- RGB conversion.
- Tensor conversion.
- Image normalization.
- Stratified dataset splitting.
- Custom PyTorch Dataset and DataLoader implementation.

### AlexNet from Scratch

A custom AlexNet architecture implemented using PyTorch, consisting of convolutional layers, ReLU activation functions, max pooling, fully connected layers, and dropout.

All model parameters are trained from scratch. Training was initially performed for 30 epochs and extended to 50 and 70 epochs.

### AlexNet Transfer Learning

A pretrained AlexNet model is loaded from Torchvision using ImageNet weights.

- Freeze all pretrained parameters.
- Replace the final fully connected layer with a 10-class classification layer.
- Train only the new classification layer.
- Save the model with the highest validation accuracy.

## Training Configuration

| Parameter | From Scratch | Transfer Learning |
|---|---|---|
| Architecture | Custom AlexNet | Torchvision AlexNet |
| Initial Weights | Random | ImageNet |
| Input Size | 224 × 224 | 224 × 224 |
| Output Classes | 10 | 10 |
| Batch Size | 32 | 32 |
| Total Epochs | 70 | 30 |
| Optimizer | Adam | Adam |
| Loss Function | Cross Entropy | Cross Entropy |
| Trainable Parameters | All | Final Layer |

## Experimental Results

### Training from Scratch

| Training Epochs | Best Validation Accuracy |
|---|---|
| 30 | 89.71% |
| 50 | 94.12% |
| 70 | 94.12% |

### Model Comparison

| Metric | From Scratch | Transfer Learning |
|---|---|---|
| Best Validation Accuracy | 94.12% | **95.59%** |
| Weighted Precision | 95% | **96%** |
| Weighted Recall | 94% | **96%** |
| Weighted F1-score | 94% | **96%** |
| Training Epochs | 70 | **30** |

### Key Findings

- Transfer learning achieved the highest validation accuracy of **95.59%**.
- The pretrained model outperformed the custom model by 1.47 percentage points.
- Transfer learning achieved better results using approximately 57% fewer training epochs.
- Training the custom AlexNet beyond 50 epochs did not improve its best validation accuracy.

These results demonstrate the practical benefits of pretrained models for small image classification datasets.

## Model Evaluation

Both approaches are evaluated using:

- Training and validation accuracy.
- Training and validation loss.
- Precision, recall, and F1-score.
- Classification reports.
- Confusion matrices.

## Project Structure

```text
Butterfly-Image-Classification/
│
├── butterfly-image-classification-using-alexnet.ipynb
├── alexnet-transfer-learning.ipynb
└── README.md
```

## Technologies

- Python
- PyTorch
- Torchvision
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Pillow
- KaggleHub
- Jupyter Notebook

## Installation

Install the required dependencies:

```bash
pip install torch torchvision pandas numpy matplotlib seaborn scikit-learn pillow kagglehub jupyter
```

## Usage

1. Clone or download the repository.
2. Install the required dependencies.
3. Open the desired Jupyter Notebook.
4. Run all cells sequentially.
5. Explore the training results and evaluation metrics.

The dataset is automatically downloaded using KaggleHub.

GPU acceleration is recommended for faster training.

## Saved Models

| Model | File |
|---|---|
| AlexNet From Scratch | `best_butterfly_alexnet.pth` |
| AlexNet Transfer Learning | `alexnet_transfer_learning.pth` |

The model weights are generated by running the corresponding notebooks.

## Notebooks Links
https://www.kaggle.com/code/heshamshahat/butterfly-image-classification-using-alexnet
https://www.kaggle.com/code/heshamshahat/alexnet-transfer-learning

## Limitations

- Only ten butterfly classes are considered.
- Evaluation is performed on a validation set rather than an independent test set.
- The custom and Torchvision AlexNet architectures are not identical.
- The experiments use different training configurations, so the results represent a practical comparison rather than a controlled study of pretrained
