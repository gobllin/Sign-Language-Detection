# Sign Language Recognition using MediaPipe and LSTM

## Overview

This project is a real-time sign language recognition system developed using MediaPipe, OpenCV, and TensorFlow. The application captures live webcam input, extracts body and hand landmarks, and uses an LSTM-based neural network to recognize sign language gestures.

The primary goal of this project was to explore computer vision, sequence modeling, and deep learning while building a complete end-to-end application from data collection to real-time prediction.

## Features

* Real-time webcam-based gesture recognition
* MediaPipe Holistic landmark extraction
* Custom dataset collection and preprocessing
* LSTM-based sequence classification
* Live gesture prediction
* Model saving and loading support

## Supported Gestures

The current version supports recognition of the following gestures:

* Yes
* No
* Bye
* I Love You

## Project Workflow

1. Capture video frames using OpenCV.
2. Extract pose, face, and hand landmarks using MediaPipe Holistic.
3. Convert landmark data into fixed-length sequences.
4. Train an LSTM model on the collected gesture data.
5. Perform real-time gesture prediction from webcam input.

## Technologies Used

* Python
* OpenCV
* MediaPipe
* TensorFlow / Keras
* NumPy
* Scikit-Learn

## Dataset

A custom dataset was created using MediaPipe landmark extraction.

* 4 gesture classes
* 50 sequences per gesture
* 30 frames per sequence

The extracted landmark sequences were used to train and evaluate the model.

## Model Architecture

The current implementation uses a baseline LSTM architecture:

* LSTM (64 units)
* LSTM (128 units)
* LSTM (64 units)
* Dense (64 units)
* Dense (32 units)
* Softmax Output Layer

## Future Improvements

Future versions of this project may include:

* Larger and more diverse gesture datasets
* Improved data collection and augmentation techniques
* Comparison of different sequence-learning architectures:

  * Baseline LSTM
  * Attention-based LSTM
  * Bidirectional LSTM
* Support for additional sign language gestures
* Improved real-time prediction accuracy
* Deployment as a desktop or web application

## What I Learned

Through this project, I gained hands-on experience with:

* Computer Vision
* Human Pose and Hand Tracking
* Sequence Modeling
* Deep Learning using LSTMs
* Dataset Collection and Preprocessing
* Real-Time Machine Learning Applications


