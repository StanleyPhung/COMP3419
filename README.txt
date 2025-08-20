This file provides instructions for setting up, running, and evaluating the code in this Kaggle notebook. Please follow these steps to execute the notebook, reproduce the model training, and generate the expected outputs.

Project Overview
This project performs multi-label classification of facial attributes using a modified ResNet50 model, trained on the CelebA dataset. The notebook includes all necessary steps for data loading, preprocessing, model training, and evaluation.

Requirements
Kaggle Environment
The notebook is designed to run on Kaggle with GPU enabled for better performance.
Kaggle's built-in Python environment contains most required libraries. You may still need to check that certain versions match those specified below.
Required Libraries
The following libraries are used:

tensorflow (with GPU support)
pandas
numpy
opencv-python-headless
matplotlib

CelebA Dataset: Ensure that you have the CelebA dataset available in your Kaggle environment.
In the Kaggle notebook settings, add the dataset celeba-dataset to access images and attribute labels directly.
Confirm that the following files are available:
Please take a look at the Requirements picture.
please copy the .h5 model to the input file like the epoc_h10.h5

Upload the provided .ipynb file (resnet50-added-layers.ipynb) to Kaggle.
Enable GPU in Kaggle by selecting Settings > Accelerator > GPU.
Execute All Cells:

Run all cells in the notebook sequentially.
Each cell includes specific steps for data loading, preprocessing, model architecture setup, training, and evaluation.
(if only for eval then please skip the training part)
Expected Output:

The notebook trains a ResNet50-based model for multi-label classification of facial attributes, saving the model and training history after completion.
Model checkpoints and final results are saved in the Kaggle output directory.
Evaluation:

The notebook evaluates model performance on validation data, printing metrics like validation accuracy and loss.
The final cell generates and visualizes predictions using saliency maps to highlight important regions for specific attributes.
Notes on Model Training
Mixed Precision: The model is trained with mixed_float16 precision for efficiency. Ensure that GPU support is enabled for optimal performance.
Early Stopping: Early stopping is used to prevent overfitting, with learning rate reduction applied upon plateauing.
Optimizer: The notebook uses the Adam optimizer, with options to test SGD if needed.

Additional Information
Hyperparameters: You can adjust batch size, learning rate, and other parameters within the notebook cells.
Results and Plots: The notebook generates plots for training and validation accuracy and loss, which are saved in the output directory for download.
Model Checkpoints: Each epoch saves a checkpoint, allowing you to resume training if interrupted.
