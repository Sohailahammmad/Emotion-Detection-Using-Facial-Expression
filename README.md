Real-Time Emotion Detection Using Facial Expression (CNN & OpenCV)

A real-time computer vision and deep learning application built in Python, Keras/TensorFlow, and OpenCV that detects human faces and classifies facial expressions (Happy, Sad, Angry, Surprise, Neutral, Fear, Disgust) using a pre-trained Convolutional Neural Network (model.h5).

How It Works

1. Face Detection: Uses OpenCV's Haar Cascade Classifier (haarcascade_frontalface_default.xml) to locate and crop faces from live webcam frames or input images.
2. Image Preprocessing: Converts detected face regions to grayscale, resizes them to match the model's input dimensions, and normalizes pixel arrays.
3. Emotion Classification: Passes the processed facial array into the trained CNN model (model.h5) built with Keras to predict the expression and display the confidence label on screen in real time.

Technologies Used

• Programming Language: Python 3.x
• Deep Learning: Keras, TensorFlow (Convolutional Neural Network)
• Computer Vision & Arrays: OpenCV (cv2), NumPy

Repository Structure

• emotion.py — Main execution script for real-time face capture and emotion inference.
• model.h5 — Pre-trained CNN model weights for facial expression classification.
• haarcascade_frontalface_default.xml — Pre-trained XML classifier for frontal face detection.

How to Run Locally

1. Clone the repository:bash
git clone https://github.com
cd Emotion-Detection-Using-Facial-Expression
Use code with caution.
2. Install the required libraries:bash
pip install tensorflow keras opencv-python numpy
Use code with caution.
3. Run the application:bash
python emotion.py
Use code with caution.

Output Preview

(Tip: Drag and drop a screenshot of your webcam detection window showing the bounding box and predicted emotion label right here!)
