# Car and Motorcycle Image Classification

A deep learning project that classifies images into two categories: cars and motorcycles using a Convolutional Neural Network (CNN) with transfer learning.

## Project Overview

This project uses a pretrained MobileNetV2 model to classify images of cars and motorcycles. The model was developed using TensorFlow and Keras and evaluated on a separate test dataset.

## Technologies Used

- Python
- TensorFlow
- Keras
- MobileNetV2
- Convolutional Neural Networks (CNN)
- NumPy
- Matplotlib
- Scikit-learn

## Project Objective

The objective is to develop an image classification model capable of accurately identifying whether an image contains a car or a motorcycle.

## Dataset

The dataset contains images of cars and motorcycles organized into training and testing folders.

The dataset is not included in this repository. It must be downloaded and placed in the appropriate directory before running the notebook.

Expected dataset structure:

```text
cardataset/
├── train/
│   ├── Car/
│   └── Motorcycle/
└── test/
    ├── Car/
    └── Motorcycle/
```

## Model Performance

The trained MobileNetV2 model achieved the following result:

**Test Accuracy: 98.45%**

This result represents the model's performance on the test dataset used in this project.

## Installation

Clone the repository:

```bash
git clone https://github.com/gurbanov666/Car-Motorcycle-Image-Classifier.git
```

Navigate to the project directory:

```bash
cd Car-Motorcycle-Image-Classifier
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## How to Run

1. Download and prepare the dataset using the structure described above.
2. Open `Car_Motorcycle_Classifier.ipynb` in Jupyter Notebook.
3. Run the notebook cells to explore the dataset, train the model, and evaluate its performance.

## Project Structure

```text
Car-Motorcycle-Image-Classifier/
├── Car_Motorcycle_Classifier.ipynb
├── README.md
└── requirements.txt
```

## Future Improvements

- Test the model on a wider variety of real-world images.
- Improve generalization through data augmentation.
- Develop a simple web application for image classification.

## Author

Raul Gurbanov
