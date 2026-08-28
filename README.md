# Real-Time Sign Language Detection System

An advanced Computer Vision and Machine Learning application designed to recognize and interpret American Sign Language (ASL) gestures in real-time via a webcam feed.

## Key Features
* Real-time hand tracking and landmark extraction using MediaPipe.
* Robust gesture classification using a trained Machine Learning model.
* Clean and interactive Flask web interface for live inference.
* Custom dataset collection script included for retraining.

## Tech Stack
* Python
* OpenCV (Computer Vision)
* MediaPipe (Hand Landmarking)
* Scikit-Learn (Classifier Engine)
* Flask (Web Framework)

## Project Structure
* `app.py`: Main Flask application hosting the web server and processing live frames.
* `inference_classifier.py`: Independent script to run live camera detection locally.
* `train_classifier.py` & `model_train.py`: Scripts handling data preprocessing and classifier training.
* `create_dataset.py`: Streamlined pipeline to capture custom hand frames for expansion.
