# Image Classification using Transfer Learning (PyTorch)

This notebook demonstrates the implementation of **Transfer Learning using a pre-trained Convolutional Neural Network (CNN)** in PyTorch for image classification.

Instead of training a model from scratch, a pre-trained **ResNet18** model is fine-tuned to classify images into target categories by leveraging previously learned feature representations.

---

## Notebook Overview

The objective of this notebook is to apply transfer learning to improve classification performance and reduce training time.

The notebook includes:

* Loading and preprocessing image dataset
* Applying data transformations and normalization
* Loading the pre-trained ResNet18 model
* Freezing convolutional (feature extraction) layers
* Replacing the final fully connected layer
* Training the modified model using SGD
* Evaluating model performance on validation/test data

The focus is on understanding how pre-trained deep learning models can be adapted efficiently for new image classification tasks.

---

## Dataset

The notebook uses an image dataset organized into class-specific folders for supervised classification.

### Input:

* RGB images
* Transformed and normalized tensors

### Target:

* Image class labels

This is a supervised multi-class classification problem.

---

## Model Architecture

The transfer learning approach includes:

* Pre-trained **ResNet18** backbone
* Frozen convolutional base layers
* Modified fully connected classification head
* Output layer corresponding to the number of target classes

The model is trained using:

* Cross-Entropy Loss
* Stochastic Gradient Descent (SGD) Optimizer
* Defined number of epochs and learning rate

---

## Workflow

1. Import required libraries
2. Load and preprocess dataset
3. Apply transformations and normalization
4. Load pre-trained ResNet18 model
5. Freeze feature extraction layers
6. Modify final classification layer
7. Define loss function and SGD optimizer
8. Train the model
9. Evaluate performance
10. Generate predictions

---

## Technologies Used

* Python
* PyTorch
* Torchvision
* NumPy
* Matplotlib

---

## Training Credit

This notebook was completed as part of the **Machine Learning Training Program conducted by Codinza**.

**Learning Outcomes:**

* Understood the concept of Transfer Learning
* Applied a pre-trained ResNet18 model for image classification
* Modified model architecture for custom datasets
* Implemented training using SGD optimizer
* Evaluated model performance effectively
* Improved training efficiency using feature extraction

---

## Author

Kavya Garlapati || Developer || [LinkedIn ↗](https://www.linkedin.com/in/kavya-garlapati/)
