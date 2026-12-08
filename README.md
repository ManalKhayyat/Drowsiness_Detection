# Drowsiness_Detection

## Overview

This repository contains the experimental image-classification code associated with the research paper **“IoT-Based Driver Monitoring and Safety Assistance System.”**

The study investigates a hybrid visual–geometric approach to binary driver drowsiness classification. ImageNet-pretrained ResNet-18 backbones extract visual features from eye and mouth regions. These features are combined with facial landmark-based measurements, including the Eye Aspect Ratio (EAR) and Mouth Aspect Ratio (MAR), and classified using a custom FastKAN-style neural network.

Two implementations are provided: the initial ungated feature-concatenation model and an enhanced adaptive gated feature-fusion model. Both support the following output classes:
- Alert (0)
- Drowsy (1)

## Repository Contents

| Notebook | Description |
| --- | --- |
| [ResNet18-KAN.ipynb](ResNet18-KAN.ipynb) | Initial ResNet-18 + FastKAN implementation using direct feature concatenation, without an adaptive gate. |
| [Adaptive_Gated_Feature_Fusion.ipynb](Adaptive_Gated_Feature_Fusion.ipynb) | Enhanced ResNet-18 + FastKAN implementation with adaptive stream weighting, auxiliary supervision, improved preprocessing and multi-seed probability averaging. |

## Dataset

The experiments use the [UTA-RLDD image dataset](https://huggingface.co/datasets/chbh7051/UTA-RLDD_images), containing 6,924 images.



## Requirements and Execution

The implementation uses:

- Python
- Jupyter Notebook
- PyTorch and torchvision
- OpenCV
- dlib
- Hugging Face Datasets
- NumPy and pandas
- Scikit-learn
- Matplotlib
- tqdm

A CUDA-enabled GPU is recommended for training.



