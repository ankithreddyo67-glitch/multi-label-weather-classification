
Multi-Label Binary Classification for Multi-Weather Prediction with MLflow Integration
Abstract
Weather condition recognition plays an important role in intelligent transportation systems, autonomous vehicles, and environmental monitoring. This project proposes a deep learning-based multi-label binary classification system to identify multiple weather conditions from outdoor images. The system detects five weather conditions: sunny, cloudy, foggy, rainy, and snowy. Unlike traditional single-label classification, the proposed approach allows multiple weather conditions to be identified simultaneously using the One-vs-Rest classification technique. Two convolutional neural network architectures, ResNet50 and InceptionV2, are used for feature extraction and classification. MLflow is integrated to manage experiments, track performance metrics, store model parameters, and manage trained models. The reported experimental results demonstrate that InceptionV2 achieves a mean per-label accuracy of 93.30%, while ResNet50 achieves 93.04%.

Keywords: Deep Learning, Multi-Label Classification, Weather Recognition, CNN, ResNet50, InceptionV2, MLflow, Computer Vision.

1. Introduction
Weather prediction and recognition are essential for improving road safety, transportation management, and autonomous driving systems. Traditional weather recognition systems generally classify images into a single weather category. However, real-world environments may contain multiple weather conditions simultaneously. To overcome this limitation, the proposed system uses multi-label binary classification with deep learning techniques. The system automatically extracts visual features from outdoor images and identifies different weather conditions. Furthermore, MLflow integration improves experiment management, model tracking, and reproducibility.

2. Problem Statement
Existing single-label weather classification systems cannot effectively identify multiple weather conditions present in the same image. Therefore, a multi-label classification system is required to recognize complex weather conditions simultaneously with improved accuracy and reliability.

3. Objectives
To develop a deep learning-based weather recognition system.

To identify multiple weather conditions from a single image.

To implement One-vs-Rest binary classification.

To compare ResNet50 and InceptionV2 architectures.

To integrate MLflow for experiment tracking and model management.

To evaluate model performance using accuracy, precision, recall, and F1-score.

4. Proposed System Architecture

Figure 1: Conceptual architecture of the proposed system
5. Methodology
Module

Description

Data collection

Collect outdoor weather images from two datasets.

Preprocessing

Prepare images for CNN training.

Feature extraction

Extract features using ResNet50 and InceptionV2.

Classification

Perform independent binary classification for each weather condition.

Model training

Train the deep learning models using labelled images.

Evaluation

Calculate accuracy, precision, recall and F1-score.

MLflow integration

Track experiments, parameters, metrics and trained models.

6. Experimental Results
InceptionV2 mean accuracy
93.30%
ResNet50 mean accuracy
93.04%
Weather condition

InceptionV2

ResNet50

Sunny

93.00%

92.65%

Cloudy

90.75%

90.30%

Foggy

93.20%

92.90%

Rainy

92.90%

92.90%

Snowy

96.65%

96.45%

Average

93.30%

93.04%

InceptionV2
ResNet50
0%
25%
50%
75%
100%
Sunny
Cloudy
Foggy
Rainy
Snowy
Sunny: InceptionV2 93%, ResNet50 92.7%
Cloudy: InceptionV2 90.8%, ResNet50 90.3%
Foggy: InceptionV2 93.2%, ResNet50 92.9%
Rainy: InceptionV2 92.9%, ResNet50 92.9%
Snowy: InceptionV2 96.7%, ResNet50 96.5%
The experimental results indicate that InceptionV2 performs slightly better than ResNet50 in mean per-label accuracy. Both models achieve their highest accuracy in snowy weather classification.

7. Software and Hardware Requirements
Component

Requirement

Programming language

Python

Operating system

Ubuntu 20.04 LTS

Deep learning architecture

ResNet50, InceptionV2

Experiment tracking

MLflow

GPU environment

CUDA 11.6

Containerization

Docker

Automation tool

GNU Make

Classification technique

One-vs-Rest

8. Applications
Autonomous vehicles

Intelligent transportation systems

Smart traffic monitoring

Environmental monitoring

Road safety management

Outdoor surveillance systems

Weather recognition systems

9. Conclusion
The proposed multi-label weather classification system effectively identifies multiple weather conditions from outdoor images using deep learning techniques. ResNet50 and InceptionV2 demonstrate strong classification performance, with InceptionV2 achieving a slightly higher mean per-label accuracy of 93.30%. MLflow integration provides efficient experiment tracking and model management. In the future, the system can be extended to real-time weather recognition, additional weather categories, and autonomous vehicle applications.

10. References
Multi-Label Weather Recognition Dataset – GitHub

Weather Time Classification with Road Images – Kaggle

MLflow Documentation

He et al., Deep Residual Learning for Image Recognition, 2016.

Ioffe and Szegedy, Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift, 2015.
