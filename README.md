# Monkey Species Image Classifier

A machine-learning project that classifies monkey species from images, comparing a
convolutional neural network (CNN) against a logistic-regression baseline. The best model
reached **96% accuracy**.

## What it does

- Loads and preprocesses an image dataset of different monkey species.
- Trains a **CNN** and a **logistic-regression** model and compares their performance.
- Explores how parameters such as epochs, filters, layers and activation functions affect
  accuracy and loss, tuning the model to maximise accuracy.

## Notebooks

The project is contained in Jupyter notebooks — open them and run the cells in order.

## Running

```bash
pip install jupyter numpy pandas scikit-learn tensorflow matplotlib
jupyter notebook
```

> The image dataset is not included in this repository. Point the data-loading cells at
> your local copy of the dataset before running.

## Author

Milad Alkhatib
