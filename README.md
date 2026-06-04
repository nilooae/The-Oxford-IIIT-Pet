# 🐶 Oxford-IIIT Pet Segmentation with U-Net

This project implements a U-Net model for semantic image segmentation on the Oxford-IIIT Pet Dataset using PyTorch.

## Features
- Image and mask loading
- Data preprocessing and resizing
- Train/validation split
- U-Net architecture implementation
- Model training and validation
- Pixel-wise segmentation prediction
- Accuracy evaluation
- Best model checkpoint saving

## Technologies
- Python
- PyTorch
- Torchvision
- NumPy
- OpenCV
- PIL
- Matplotlib
- Scikit-learn
- TQDM

## Output
The best trained model is saved as:

```text
best_unet_oxford_pet.pth
```

## Dataset
Oxford-IIIT Pet Dataset:
- Pet images
- Segmentation masks (trimaps)
- Train/Test splits

## Goal
Classify each pixel into one of the following classes:
- Pet
- Background
- Boundary
