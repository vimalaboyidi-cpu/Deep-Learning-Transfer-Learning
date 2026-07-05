# Deep Learning Image Classification using Transfer Learning

## Objective
Build an image classification model using TensorFlow and a pretrained MobileNetV2 model.

## Dataset
Fashion MNIST

## Framework
TensorFlow / Keras

## Pretrained Model
MobileNetV2

## Features
- Transfer Learning
- Data Augmentation
- Training and Validation
- Accuracy & Loss Curves
- Model Saving

## Files
- Task_Deep_Learning_Transfer_Learning.ipynb
- deep_learning_model.h5

## Environment Setup

Install the required packages:

```bash
pip install tensorflow matplotlib numpy
```

## Run the Notebook

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Run all cells from top to bottom.
3. The trained model will be saved as:

```
deep_learning_model.h5
```

## Inference

```python
import tensorflow as tf

model = tf.keras.models.load_model("deep_learning_model.h5")
```
