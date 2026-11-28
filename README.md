# CNN Image Classification Using Deep Learning

## Project Overview

This project implements a Convolutional Neural Network (CNN) using TensorFlow and Keras to classify images from the CIFAR-10 dataset.

The model learns visual features from images and classifies them into 10 different categories.

## Dataset

The CIFAR-10 dataset contains:

- 60,000 colour images.
- 50,000 training images.
- 10,000 testing images.
- 10 different image classes.
- Image dimensions: 32 × 32 × 3.

### Classes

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

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Seaborn
- Jupyter Notebook

## CNN Architecture

The model consists of:

1. Convolutional Layer (32 filters)
2. Max Pooling Layer
3. Convolutional Layer (64 filters)
4. Max Pooling Layer
5. Flatten Layer
6. Fully Connected Layer (64 neurons)
7. Output Layer (10 neurons with Softmax)

## Project Workflow

1. Import libraries.
2. Load the CIFAR-10 dataset.
3. Explore the dataset.
4. Normalize image pixel values.
5. Build CNN architecture.
6. Compile the model.
7. Train the model.
8. Evaluate model performance.
9. Generate predictions.
10. Visualize the confusion matrix.

## Model Training

The initial model was trained for 3 epochs due to hardware limitations.

## How to Run

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open Jupyter Notebook:

```bash
jupyter notebook
```

Open `CNN_Image_Classification.ipynb` and run the cells.

The CIFAR-10 dataset will be downloaded automatically by TensorFlow if it is not already available.

## Future Improvements

- Data Augmentation
- Dropout
- Batch Normalization
- Hyperparameter Tuning
- Improved CNN Architecture
- Model Accuracy Optimization

## Author

Massihuddin Khan
