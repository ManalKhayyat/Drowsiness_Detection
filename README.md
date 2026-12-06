# Drowsiness_Detection

## Overview

This repository contains the experimental code used in a research paper **“IoT-Based Driver Monitoring and Safety Assistance System.”** . The proposed classification approach combines visual features extracted using ResNet-18 with facial geometric features, including the Eye Aspect Ratio (EAR) and Mouth Aspect Ratio (MAR). A custom FastKAN-style classification head distinguishes between two driver states: **alert** and **drowsy**.

## Experimental Configurations

- **Eye only:** Eye and eyebrow images combined with nine eye-related geometric features.
- **Mouth only:** Mouth images combined with five mouth-related geometric features.
- **Eye + Mouth:** Feature-level fusion of both streams.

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



