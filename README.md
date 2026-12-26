CodeAlpha Internship – Task 4

Object Detection and Tracking

<p align="center">
  <b>AI-Based Object Detection and Tracking using Python</b>
</p>📌 Project Overview

This project focuses on detecting and tracking objects in video streams using computer vision and deep learning techniques.

The system identifies objects in video frames, detects their locations, and tracks their movement across consecutive frames. It helps demonstrate how AI-powered object detection and tracking can be applied to real-world computer vision applications.

This project was developed as part of the CodeAlpha Artificial Intelligence Internship – Task 4.

🎯 Objectives

- Detect objects in images and video frames.
- Identify object classes using a pretrained deep learning model.
- Track detected objects across multiple frames.
- Assign tracking IDs to objects.
- Visualize detected objects using bounding boxes and labels.
- Generate processed video output with tracking information.

🛠️ Technologies Used

Technology| Purpose
Python| Programming language
YOLOv8| Object detection
OpenCV| Video processing and visualization
Deep SORT| Multi-object tracking
NumPy| Numerical operations
Google Colab| Development and execution environment

✨ Key Features

- AI-powered object detection
- Video frame processing
- Multi-object tracking
- Tracking ID assignment
- Bounding box visualization
- Object class labeling
- Processed video generation
- Computer vision workflow implementation

⚙️ Project Workflow

1. Load the input video.
2. Initialize the object detection model.
3. Read the video frame by frame.
4. Detect objects in each frame.
5. Extract bounding boxes and class labels.
6. Pass detections to the tracking algorithm.
7. Assign and update tracking IDs.
8. Draw bounding boxes and tracking labels.
9. Generate the processed output video.

📂 Project Structure

CodeAlpha_ObjectDetectionTracking/
│
├── CodeAlpha_ObjectDetectionTracking.ipynb
├── README.md
└── output/
    └── tracked_video.mp4

Note: The output folder is created when the notebook generates output files.

🚀 Getting Started

Requirements

- Python 3.x
- Google Colab or Jupyter Notebook
- Required Python libraries
- Input video file

Installation

Install the required libraries in your notebook:

!pip install ultralytics opencv-python numpy

Install additional tracking dependencies if required by your notebook.

Run the Project

1. Clone or download this repository.
2. Open the notebook in Google Colab.
3. Install the required dependencies.
4. Upload or select an input video.
5. Run the notebook cells in sequence.
6. View the object detection and tracking results.
7. Download the processed video if generated.

📊 Applications

- Traffic monitoring
- Smart surveillance
- Pedestrian tracking
- Sports analytics
- Autonomous systems
- Retail analytics
- Computer vision research

🎓 Internship Details

Program: CodeAlpha Artificial Intelligence Internship

Task: Task 4 – Object Detection and Tracking

Domain: Artificial Intelligence / Machine Learning / Computer Vision

