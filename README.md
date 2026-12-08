# Facial Expression Recognition using CNN

A Deep Learning project that uses a Convolutional Neural Network (CNN) to recognize human facial expressions from images using the RAF-DB dataset.

## Project Overview

This project implements a CNN-based facial expression recognition system. It classifies facial images into seven emotion categories.

## Dataset

**RAF-DB (Real-world Affective Faces Database)**

The project uses seven expression classes:

- Angry
- Disgust
- Fear
- Happy
- Neutral
- Sad
- Surprise

The dataset is not included in this repository. Users must obtain it separately and arrange the image folders according to the notebook's expected directory structure.

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- OpenCV
- Scikit-learn
- Google Colab

## Model Details

- Model: Convolutional Neural Network (CNN)
- Input image size: 100 × 100
- Input channels: RGB
- Number of classes: 7
- Optimizer: Adam
- Loss function: Categorical Crossentropy
- Training epochs: 30
- Data augmentation and class weighting

## Project Structure

```text
Facial-Expression-Recognition-CNN/
│
├── Facial_Expression_Project.ipynb
└── README.md
```

## How to Run

1. Open the notebook using Google Colab.
2. Configure Google Drive access.
3. Place the RAF-DB dataset in the directory structure specified in the notebook.
4. Run the notebook cells to prepare the dataset and train the CNN model.
5. Alternatively, load the previously trained model to perform predictions without retraining.
6. Upload a facial image and view the predicted emotion.

## Model Prediction

The trained model predicts one of seven facial expressions from an input image.

## Future Improvements

- Improve model accuracy and generalization.
- Experiment with deeper CNN architectures.
- Deploy the model through a web application.
- Integrate real-time facial expression recognition using a webcam.

## Author

**Hamid Hassan**

GitHub: [hamid22794](https://github.com/hamid22794)
