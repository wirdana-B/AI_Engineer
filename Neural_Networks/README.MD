# Neural Networks - Image Classification Using CNN

## Project Overview

This project focuses on building and improving a Convolutional Neural Network (CNN) using TensorFlow and Keras for image classification.

The project uses the CIFAR-10 dataset, which contains 60,000 color images across 10 different categories.

The main objective is to understand how neural networks and convolutional layers work in image classification and how model architecture improvements can affect prediction accuracy.

Two CNN architectures are developed and evaluated:

- **Baseline CNN Model** – A basic convolutional neural network architecture.
- **Improved CNN Model** – An enhanced architecture with more convolutional filters and a larger dense layer.

Both models are trained and evaluated to compare their classification performance.

## Project Structure

```text
Neural_Networks/
│
├── Neural_networks_project.ipynb
└── README.md
```

### File Description

| File | Description |
|---|---|
| `Neural_networks_project.ipynb` | Jupyter Notebook containing dataset preparation, CNN model development, training, evaluation, and visualization. |
| `README.md` | Project documentation. |

## Dataset

**Dataset:** CIFAR-10

**Source:** [CIFAR-10 Dataset - TensorFlow](https://www.tensorflow.org/datasets/catalog/cifar10)

CIFAR-10 is a widely used image classification dataset containing 60,000 color images divided into 10 categories.

### Dataset Information

| Property | Value |
|---|---|
| Total Images | 60,000 |
| Training Images | 50,000 |
| Testing Images | 10,000 |
| Image Dimensions | 32 × 32 |
| Image Channels | 3 (RGB) |
| Number of Classes | 10 |

### Image Categories

The CIFAR-10 dataset contains the following categories:

1. Airplane
2. Automobile
3. Bird
4. Cat
5. Deer
6. Dog
7. Frog
8. Horse
9. Ship
10. Truck

## Technologies & Libraries

The following tools and libraries are used:

- **Python** – Programming language.
- **TensorFlow** – Deep learning framework.
- **Keras** – High-level neural network API.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualization.

### Deep Learning Components

| Component | Description |
|---|---|
| Conv2D | Extracts image features using convolutional filters. |
| MaxPooling2D | Reduces spatial dimensions of feature maps. |
| Flatten | Converts feature maps into a one-dimensional vector. |
| Dense | Performs classification using fully connected layers. |
| Dropout | Helps reduce overfitting during training. |
| ReLU | Activation function used in hidden layers. |
| Softmax | Converts output values into class probabilities. |
| Adam | Optimization algorithm used to update model weights. |

## Deep Learning Workflow

### 1. Import Libraries

Import the required TensorFlow and Keras components.

```python
import tensorflow as tf

from tensorflow.keras.datasets import cifar10
from tensorflow.keras.utils import to_categorical
from tensorflow.keras.models import Sequential

from tensorflow.keras.layers import (
    Conv2D,
    MaxPool2D,
    Flatten,
    Dense,
    Dropout
)

import matplotlib.pyplot as plt
```

### 2. Load Dataset

Load the CIFAR-10 dataset using TensorFlow.

```python
(x_train, y_train), (x_test, y_test) = cifar10.load_data()
```

The dataset is automatically divided into training and testing sets:

- Training: 50,000 images.
- Testing: 10,000 images.

Each image has a dimension of 32 × 32 pixels with 3 RGB color channels.

### 3. Normalize Pixel Values

Normalize pixel values from the original range of 0–255 into a range of 0–1.

```python
x_train = x_train.astype('float32') / 255.0
x_test = x_test.astype('float32') / 255.0
```

**Purpose:**

- Improve numerical stability.
- Help the model learn more efficiently.
- Make input values consistent.

### 4. One-Hot Encoding

Convert target labels into categorical representations.

```python
y_train = to_categorical(y_train, 10)
y_test = to_categorical(y_test, 10)
```

For example, a class label of 2 becomes:

```text
[0, 0, 1, 0, 0, 0, 0, 0, 0, 0]
```

This representation is used with categorical cross-entropy loss.

### 5. Build the Baseline CNN Model

Create the initial CNN architecture.

```python
model = Sequential([
    Conv2D(32, (3, 3), activation='relu',
           input_shape=(32, 32, 3)),

    MaxPool2D((2, 2)),

    Conv2D(64, (3, 3), activation='relu'),

    MaxPool2D((2, 2)),

    Flatten(),

    Dense(128, activation='relu'),

    Dropout(0.5),

    Dense(10, activation='softmax')
])
```

**Architecture explanation:**

- First Conv2D: Extracts basic image features using 32 filters.
- First MaxPooling: Reduces feature map dimensions.
- Second Conv2D: Extracts more complex features using 64 filters.
- Second MaxPooling: Further reduces spatial dimensions.
- Flatten: Converts feature maps into a vector.
- Dense: Learns patterns for classification.
- Dropout: Reduces overfitting.
- Output: Predicts probabilities for 10 image categories.

### 6. Compile the Baseline Model

Configure the optimizer, loss function, and evaluation metric.

```python
model.compile(
    optimizer='adam',
    loss='categorical_crossentropy',
    metrics=['accuracy']
)
```

### 7. Train the Baseline Model

Train the baseline CNN model using the training dataset.

```python
history = model.fit(
    x_train,
    y_train,
    validation_split=0.2,
    epochs=10,
    batch_size=64,
    verbose=1
)
```

Training configuration:

| Parameter | Value |
|---|---|
| Epochs | 10 |
| Batch Size | 64 |
| Validation Split | 20% |
| Optimizer | Adam |
| Loss Function | Categorical Crossentropy |

### 8. Evaluate the Baseline Model

Evaluate the baseline model using the testing dataset.

```python
loss, accuracy = model.evaluate(
    x_test,
    y_test,
    verbose=0
)

print(f"Baseline model test accuracy: {accuracy:.4f}")
```

### 9. Build an Improved CNN Model

Develop a second CNN architecture with more convolutional filters and a larger dense layer.

```python
improved_model = Sequential([
    Conv2D(64, (5, 5), activation='relu',
           input_shape=(32, 32, 3)),

    MaxPool2D((2, 2)),

    Conv2D(128, (5, 5), activation='relu'),

    MaxPool2D((2, 2)),

    Flatten(),

    Dense(256, activation='relu'),

    Dropout(0.5),

    Dense(10, activation='softmax')
])
```

**Improvements:**

- Increased the first convolutional layer from 32 to 64 filters.
- Increased the second convolutional layer from 64 to 128 filters.
- Changed convolutional kernel size from 3 × 3 to 5 × 5.
- Increased the dense layer from 128 to 256 neurons.

These changes allow the model to learn different image representations and more complex patterns.

### 10. Compile the Improved Model

Compile the improved architecture using the Adam optimizer.

```python
optimizer = tf.keras.optimizers.Adam(
    learning_rate=0.001
)

improved_model.compile(
    optimizer=optimizer,
    loss='categorical_crossentropy',
    metrics=['accuracy']
)
```

### 11. Train the Improved Model

Train the improved CNN model for 20 epochs.

```python
improved_history = improved_model.fit(
    x_train,
    y_train,
    validation_split=0.2,
    epochs=20,
    batch_size=64,
    verbose=1
)
```

### 12. Evaluate the Improved Model

Evaluate the improved model using the testing dataset.

```python
improved_loss, improved_accuracy = improved_model.evaluate(
    x_test,
    y_test,
    verbose=0
)

print(
    f"Improved model test accuracy: {improved_accuracy:.4f}"
)
```

### 13. Visualize Training and Validation Accuracy

Visualize model accuracy across training epochs.

```python
plt.plot(
    improved_history.history['accuracy'],
    label='Training accuracy'
)

plt.plot(
    improved_history.history['val_accuracy'],
    label='Validation accuracy'
)

plt.title('Accuracy Over Epochs')
plt.xlabel('Epochs')
plt.ylabel('Accuracy')
plt.legend()
plt.show()
```

This visualization helps analyze how the model learns and how well it performs on validation data.

### 14. Visualize Training and Validation Loss

Visualize the loss values during training.

```python
plt.plot(
    improved_history.history['loss'],
    label='Training loss'
)

plt.plot(
    improved_history.history['val_loss'],
    label='Validation loss'
)

plt.title('Loss Over Epochs')
plt.xlabel('Epochs')
plt.ylabel('Loss')
plt.legend()
plt.show()
```

This visualization helps identify potential overfitting and observe the model's learning behavior.

## Model Evaluation Results

The following results were obtained from the executed notebook.

| Model | Epochs | Test Accuracy |
|---|---:|---:|
| Baseline CNN | 10 | 67.47% |
| Improved CNN | 20 | 70.93% |

### Performance Comparison

The improved CNN model achieved a higher test accuracy compared to the baseline model.

**Accuracy improvement:**

- Baseline Model: 67.47%
- Improved Model: 70.93%
- Improvement: 3.46 percentage points.

The results demonstrate that modifying CNN architecture can improve image classification performance.

## Key Learning Objectives

Through this project, I practiced and improved my understanding of:

1. Understanding image datasets and image classification.
2. Loading image datasets using TensorFlow.
3. Understanding image normalization.
4. Applying one-hot encoding to target labels.
5. Understanding convolutional neural networks.
6. Working with convolutional filters and feature maps.
7. Understanding MaxPooling and Flatten layers.
8. Building neural networks using Keras Sequential.
9. Training models using the Adam optimizer.
10. Evaluating models using testing accuracy.
11. Comparing baseline and improved CNN architectures.
12. Visualizing training and validation accuracy and loss.
13. Understanding overfitting and model generalization.

## Future Improvements

- Experiment with different convolutional filter sizes.
- Implement Batch Normalization.
- Apply Data Augmentation to improve generalization.
- Experiment with learning rate scheduling.
- Add Early Stopping to prevent unnecessary training.
- Implement a deeper CNN architecture.
- Compare CNN performance with Transfer Learning models such as MobileNet and ResNet.
- Evaluate the model using a confusion matrix and classification report.

## How to Run This Project

### 1. Clone the Repository

```bash
git clone https://github.com/wirdana-B/AI_Engineer.git
```

### 2. Navigate to the Project Folder

```bash
cd AI_Engineer
cd Neural_Networks
```

### 3. Install Required Libraries

```bash
pip install tensorflow matplotlib
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open `Neural_networks_project.ipynb` and execute the notebook cells sequentially.

---

**Author:** Wirdana

**Programming Language:** Python

**Framework:** TensorFlow / Keras

**Project Category:** Deep Learning / Neural Networks / Computer Vision
