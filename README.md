# Grocery Store Image Classification

## Overview
This notebook demonstrates image classification of grocery store items using a convolutional neural network (CNN) built with TensorFlow and Keras. The model is trained on a custom grocery item dataset with images resized to 32x32 pixels. Data augmentation techniques are applied to improve the model's generalization.

## Features
- Loading and preprocessing images with resizing and normalization  
- One-hot encoding of labels based on dataset classes  
- Data augmentation including rotation, shifts, shearing, zoom, and flips  
- CNN architecture with multiple convolutional layers and dropout for regularization  
- Training with model checkpoints to save the best performing model  
- Visualization of training and validation loss and accuracy  
- Final evaluation on a test set

## Tech Stack
- Python  
- Jupyter Notebook / Google Colab  
- TensorFlow and Keras  
- scikit-learn  
- PIL (Python Imaging Library)  
- Matplotlib

## How to Use
1. Upload `HW1_data_updated.zip` to your Google Drive.  
2. Run the notebook in Google Colab or Jupyter environment.  
3. The notebook will unzip and preprocess the dataset, then train the CNN model.  
4. Visualize training progress through plots included in the notebook.  
5. The best model is saved automatically and evaluated on the test set.

## Status
This notebook is organized and documented for presentation and sharing on GitHub.