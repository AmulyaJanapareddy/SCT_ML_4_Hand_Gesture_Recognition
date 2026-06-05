# Hand Gesture Recognition using CNN

## Overview
This project implements a Hand Gesture Recognition system using a Convolutional Neural Network (CNN). The model classifies different hand gestures from image data and achieves high accuracy on the LeapGestRecog dataset.

## Dataset
LeapGestRecog Dataset

## Technologies Used
- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn

## Methodology
1. Loaded gesture images from the LeapGestRecog dataset.
2. Resized all images to 64×64 pixels.
3. Normalized image pixel values.
4. Encoded gesture labels.
5. Split data into training and testing sets.
6. Built a CNN model with convolution and pooling layers.
7. Trained the model using the Adam optimizer.
8. Evaluated performance and plotted accuracy curves.

## Model Performance
- Test Accuracy: 99.95%
- Loss: 0.0029

## Gesture Classes
- Palm
- L
- Fist
- Fist Moved
- Thumb
- Index
- OK
- Palm Moved
- C
- Down

## Outcome
The model successfully recognizes and classifies hand gestures with very high accuracy.