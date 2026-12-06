# Real-Time Face & Smile Detection using OpenCV

A computer vision project built with **Python and OpenCV** that detects human faces and smiles in real time using a webcam. The system uses Haar Cascade Classifiers to identify facial features and automatically captures images when a smile is detected.

## Project Overview

This project demonstrates the practical implementation of Computer Vision techniques using OpenCV. It accesses a live webcam feed, detects faces, identifies smiles, and saves captured images automatically.

The project is a beginner-friendly introduction to real-time image processing and AI-based facial detection.

## Features

- Real-time face detection using a webcam.
- Smile detection using Haar Cascade Classifiers.
- Live video processing with OpenCV.
- Automatic image capturing when a smile is detected.
- Displays face and smile detection rectangles.
- Press `Q` to exit the application.

## Technologies Used

- **Python** – Programming Language
- **OpenCV** – Computer Vision Library
- **Haar Cascade Classifier** – Face and Smile Detection
- **Webcam** – Real-Time Video Input

## Project Structure

```text
Face-and-Smile-Detection/
│
├── dataset/
│   ├── haarcascade_frontalface_default.xml
│   └── haarcascade_smile.xml
│
├── main.py
├── README.md
└── requirements.txt
```

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Face-and-Smile-Detection.git
```

### 2. Navigate to Project Directory

```bash
cd Face-and-Smile-Detection
```

### 3. Install Required Libraries

```bash
pip install opencv-python
```

Alternatively, install dependencies using:

```bash
pip install -r requirements.txt
```

### 4. Download Haar Cascade Files

Make sure the following XML files are available inside the `dataset` folder:

- `haarcascade_frontalface_default.xml`
- `haarcascade_smile.xml`

You can find these files in the official OpenCV GitHub repository:

https://github.com/opencv/opencv/tree/master/data/haarcascades

### 5. Run the Project

```bash
python main.py
```

## How to Use

1. Connect a webcam to your computer.
2. Run the Python script.
3. Allow the application to access your webcam.
4. The system will detect faces and smiles in real time.
5. Detected faces and
