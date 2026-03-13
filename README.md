# Udbhavan-CODEX
Contains all the files for the semantic segmentation files

The link to Google Colab Notebook :
https://colab.research.google.com/drive/1bs7s638vvmdGfKvDy7Z5JdwsXFEYrfwS#scrollTo=8I-gR6RlQotg


Offroad Terrain Segmentation using Deep Learning
Project Overview
Autonomous vehicles operating in off-road environments face significant challenges due to unstructured terrain, irregular obstacles, and the absence of clear road boundaries.
This project focuses on developing a deep learning-based semantic segmentation model capable of identifying traversable terrain in off-road environments using camera images.
The model analyzes input images and produces a segmentation mask highlighting areas that are safe for navigation.
Such systems can be used in autonomous ground vehicles, agricultural robots, search and rescue robots, and off-road exploration platforms.

Problem Statement
Off-road navigation is significantly more complex than structured road environments.
Key challenges include:
Lack of defined lanes or road markings
Highly variable terrain conditions
Obstacles such as rocks, vegetation, and uneven surfaces
The goal of this project is to build a machine learning model that can automatically segment traversable terrain from camera images, enabling autonomous systems to make better navigation decisions.

Dataset
The model was trained using the Offroad Segmentation Dataset.
The dataset consists of RGB terrain images along with corresponding segmentation masks that provide pixel-level annotations of terrain regions.
The dataset is divided into training and validation sets.
Images were resized to 256 × 256 resolution before being used for training.
Each segmentation mask represents terrain areas at the pixel level.

Data Preprocessing
Several preprocessing steps were applied before training the model.
Images were resized to a fixed resolution of 256 × 256.
Segmentation masks were converted from grayscale values to binary masks using thresholding.
Binary masks represent terrain as foreground pixels and non-terrain regions as background pixels.
These preprocessing steps ensure consistent input for the model and improve training stability.

Data Augmentation
To improve model generalization and robustness, several data augmentation techniques were applied.
These included horizontal flipping, vertical flipping, random rotations, brightness and contrast adjustments, and noise addition.
Augmentation helps the model learn terrain features under different environmental conditions and reduces overfitting.

Model Architecture
The segmentation model is based on a convolutional neural network architecture designed to perform pixel-level classification.
The model follows an encoder–decoder structure.
The encoder extracts features from the input image, capturing important visual patterns.
The decoder reconstructs spatial information and generates the final segmentation mask.
This architecture allows the model to predict terrain regions for every pixel in the image.

Training Details
The model was trained using the PyTorch deep learning framework.
Training was performed using GPU acceleration in Google Colab.
Key training parameters include:

Optimizer: Adam
Learning Rate: 0.0001
Loss Function: Binary Cross Entropy with Logits
Number of Epochs: 20
Input Image Size: 256 × 256
These settings provided stable training and efficient convergence.

Evaluation Metric
The performance of the model was evaluated using the Intersection over Union metric.
Intersection over Union measures the overlap between the predicted segmentation mask and the ground truth mask.
It is calculated as the ratio of the intersection area to the union area between prediction and ground truth.
Higher IoU values indicate better segmentation performance.

Results
The trained model achieved a baseline Intersection over Union score of approximately 0.89 on the validation dataset.
This result indicates strong segmentation performance and accurate terrain identification.
Model Deployment
The trained model is stored and shared using the Hugging Face Model Hub.

The model repository is available at:
https://huggingface.co/sidra-ai/offroad-segmentation
The model file can be downloaded and reused for inference in other projects.
Using Hugging Face enables easy sharing, version control, and reproducibility.

Project Workflow
The overall project workflow includes:
Dataset preparation
Data preprocessing
Data augmentation
Model training
Prediction generation
IoU evaluation
Model deployment to Hugging Face

Future Improvements
Future work may include using more advanced segmentation architectures such as U-Net or DeepLabV3.
Training with larger and more diverse terrain datasets may further improve model performance.
Optimizing the model for real-time inference and deploying it in robotic navigation systems are also potential future directions.

Applications
This model can be applied to several real-world scenarios including:
Autonomous vehicle navigation
Agricultural robotics
Outdoor robotic exploration
Terrain mapping
Search and rescue missions

Technology Stack
Python
PyTorch
Google Colab
Hugging Face Hub
OpenCV
Albumentations for data augmentation

Contributors

Team Lead : Tahmina Sadaf
Member : Syeda Hania
Member : Syeda Sidra Maheen



Acknowledgments

We acknowledge the dataset providers, open-source machine learning community, and the Hugging Face platform for enabling model sharing and reproducibility.
