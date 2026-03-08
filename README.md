# Image Classification using Transfer Learning and Model Interpretability

This project explores deep learning approaches for image classification using transfer learning. 
Multiple convolutional neural network (CNN) architectures were evaluated and compared, followed by interpretability analysis of the best-performing model.

## Project Overview

The goal of this project was to evaluate how different pre-trained CNN architectures perform on an image classification task and analyze model behavior using interpretability techniques.

Models evaluated:

- VGG16
- ResNet50
- EfficientNetB0
- Xception

The best performing model was further analyzed using explainability techniques such as Grad-CAM and occlusion sensitivity.

---

## Dataset

The dataset consists of images with a fixed size of **165×165 pixels**, divided into:

- Training set
- Validation set
- Test set

Data preprocessing included:

- Image normalization
- Data augmentation
- Removal of corrupted images

---

## Model Training

Transfer learning was applied using pretrained models from **TensorFlow/Keras**.

Training techniques included:

- Fine-tuning pretrained layers
- Early stopping
- Validation monitoring

### Model Performance

| Model | Validation Accuracy |
|------|------|
| VGG16 | 0.89 |
| ResNet50 | 0.92 |
| EfficientNetB0 | 0.93 |
| Xception | **0.9407** |

Xception achieved the best performance and was selected for further analysis.

---

## Model Interpretability

To understand how the model makes predictions, several interpretability methods were applied:

### Grad-CAM
Visualizes regions of the image that contribute most to the prediction.

### Occlusion Sensitivity
Evaluates prediction changes when parts of the image are hidden.

### Edge Removal
Tests whether predictions depend heavily on image boundaries.

These experiments showed that the model relies mainly on **internal image features rather than edge information**.

---

## Key Findings

- Xception demonstrated the strongest generalization performance.
- Grad-CAM showed the model focuses on central discriminative patterns.
- Performance degraded significantly when more than 50% of the image was occluded.

---

## Technologies Used

- Python
- TensorFlow / Keras
- Google Colab
- NumPy
- Matplotlib
- OpenCV

---
