# Real-Time Sign Language Detection System

## Project Overview
This project demonstrates a real-time American Sign Language (ASL) gesture recognition system. It uses computer vision to track hand movements via a webcam and applies a machine learning model to instantly predict alphabet signs (A to Z) from a live video feed.

## Features
* Designed an end-to-end computer vision and machine learning pipeline.
* Extracted 21-point geometric hand landmarks using Google MediaPipe.
* Trained an optimized Random Forest classifier engine for gesture prediction.
* Built a live Flask web application interface for interactive, real-time detection.
* Provided full support for custom dataset collection and model retraining.

## Technologies Used
* Python
* OpenCV & MediaPipe
* Scikit-Learn
* Flask
* NumPy & Pickle

## Project Structure
* `templates/home.html` — Web UI layout for the interactive browser interface.
* `app.py` — Runs the main Flask web server and live streaming video feed.
* `inference_classifier.py` — Standalone script to execute direct webcam prediction locally.
* `create_dataset.py` — Script to capture and extract hand landmark coordinate data.
* `train_classifier.py` & `model_train.py` — Prepares data, trains the model, and exports weights (`model.p`).
