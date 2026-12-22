# MNIST Digit Recognition Using Neural Networks

## Project Overview
This project uses a neural network to recognize handwritten digits from 0 to 9 using the MNIST dataset. The model is developed using Python and TensorFlow/Keras.

## Objectives
- To understand handwritten digit recognition.
- To train a neural network using the MNIST dataset.
- To evaluate model performance.
- To predict digits from uploaded handwritten images.

## Dataset
The MNIST dataset contains 70,000 grayscale images of handwritten digits:
- 60,000 training images
- 10,000 testing images
- Image size: 28 × 28 pixels
- Classes: 0 to 9

## Technologies Used
- Python
- NumPy
- Matplotlib
- TensorFlow and Keras
- Scikit-learn
- Seaborn
- Google Colab

## Model Architecture
- Flatten layer
- Dense layer with 128 neurons and ReLU activation
- Dropout layer (0.2)
- Output layer with 10 neurons and Softmax activation

## Model Performance
- Test Accuracy: 97.66%
- Test Loss: 0.0765
- Training Epochs: 5

## Project Files
- `MNIST_Digit_Recognition.ipynb` – Jupyter/Google Colab notebook.
- `mnist_digit_recognition.py` – Python source code.
- `mnist_digit_model.keras` – Trained neural network model.
- `01_Dataset.png` to `10_Final_Prediction.png` – Project screenshots.
- `MNIST_Digit_Recognition_Project_Report_with_Code.docx` – Detailed project report.
- PDF version of the project report.
- `MNIST_Digit_Recognition_Project_Presentation.pptx` – Project presentation.

## How to Run
1. Open the notebook in Google Colab or Jupyter Notebook.
2. Install the required libraries if they are not already available.
3. Run the notebook cells in order.
4. The model will train and evaluate on the MNIST dataset.
5. Upload a handwritten digit image to test the prediction feature.

## Conclusion
The neural network successfully recognizes handwritten digits and achieved approximately 97.66% test accuracy on the MNIST test dataset.
