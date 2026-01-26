# 🍲 StreetFoodBD

A Comprehensive Image Dataset and Classification System for Bangladeshi Street Foods

📌 Overview

StreetFoodBD is a machine learning project focused on image-based classification of Bangladeshi street foods.
The project introduces a custom-curated dataset and evaluates multiple machine learning and deep learning models to identify different types of street food from images.

This work aims to contribute toward local food recognition, cultural dataset creation, and comparative model analysis in computer vision.

# 🎯 Objectives

Build an image classification system for Bangladeshi street foods

Create a custom dataset using real-world data

Compare traditional machine learning and deep learning approaches

Analyze model performance and limitations

# 📂 Dataset Creation

The StreetFoodBD dataset was created using a combination of:

📷 Manual photography (real street food images)

🌐 Web scraping from publicly available online sources

# Dataset characteristics:

Multiple Bangladeshi street food categories

Diverse lighting, background, and orientation

Realistic, non-studio images

To improve model performance, the dataset was enhanced using:

Data preprocessing (resizing, normalization)

Data augmentation (rotation, flipping, zooming)

Class balancing techniques

# 🧠 Models Implemented

The following models were implemented and compared:

1️⃣ Convolutional Neural Network (CNN)

Custom CNN architecture

Trained from scratch

Baseline deep learning model

2️⃣ CNN with Transfer Learning (VGG19)

Pretrained VGG19 model

Fine-tuned on StreetFoodBD dataset

Achieved better feature extraction and generalization

3️⃣ Random Forest Classifier

Traditional machine learning approach

Extracted image features used as input

Used as a non-deep-learning comparison baseline

⚙️ Tools & Technologies

Programming Language: Python

Libraries & Frameworks:

TensorFlow / Keras

Scikit-learn

NumPy

OpenCV

Matplotlib

Models: CNN, VGG19 (Transfer Learning), Random Forest

# 🧪 Training Pipeline

Image loading and preprocessing

Dataset augmentation and balancing

Model training

Validation and evaluation

Performance comparison across models

# 📊 Evaluation

Models were evaluated using:

Accuracy

Training and validation performance

Comparative analysis between deep learning and traditional ML methods

The transfer learning approach (VGG19) showed improved performance compared to the custom CNN and Random Forest, highlighting the effectiveness of pretrained models for limited datasets.
