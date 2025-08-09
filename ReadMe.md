AI Real-Time Road Tracking System

A high-performance, real-time multi-object tracking (MOT) system designed to accurately detect and track vehicles in complex driving scenarios. This project leverages a custom-trained YOLOv5 model and the lightweight Norfair tracking library to achieve robust and persistent object tracking, even in challenging lighting and environmental conditions.


Key Features

Real-Time Multi-Object Tracking: Smoothly tracks multiple vehicles simultaneously in video streams.
Custom-Trained Detector: Utilizes a custom YOLOv5 model trained on a large, diverse dataset from Roboflow for superior accuracy and generalization.
High Robustness: Engineered to maintain stable tracking across varied lighting conditions, camera angles, and occlusions.
Persistent Identity: Employs a Kalman filter-based approach (via Norfair) to maintain a consistent ID for each tracked vehicle.
Performance-Driven: Systematically improved by analyzing key performance metrics such as mAP and Recall to resolve generalization failures.


Technology Stack

Primary Language: Python
Object Detection: PyTorch & YOLOv5
Object Tracking: Norfair
Dataset Management & Augmentation: Roboflow
Core Libraries: OpenCV, NumPy


How It Works

The system processes video footage through a two-stage pipeline:
Detection: The custom-trained YOLOv5 model analyzes each frame to detect and classify vehicles, outputting bounding boxes for each identified object.
Tracking: The detection data is fed to the Norfair tracker, which uses a Kalman filter to predict the movement of each vehicle, handle occlusions, and assign a persistent tracking ID across frames. The final output is a video stream with visualized bounding boxes and tracking information.


The Custom Detection Model

A key component of this project's success is the custom-trained YOLOv5 detector.

Dataset: The model was trained on a large and diverse dataset curated via Roboflow. This dataset includes thousands of images captured in various conditions (day, night, rain, snow) and from multiple perspectives, which is critical for building a robust, real-world model.
Training: The training process focused on optimizing for high mAP (mean Average Precision) and Recall, ensuring the model could not only accurately classify vehicles but also detect a high percentage of them in any given frame. This rigorous training is directly responsible for the tracker's ability to generalize to new, unseen driving environments.


The driving_video was the input.
The track_output was the output.



Installation

Open google.colab.research.com first create the object detection modal and I have provided how to create it, and how to work with and test it after the modal finishes.

Be careful that some files should be placed on drive with the current code or simply change the code.

After that, create the AI Road Tracking system and provide it with a clear video and the modal would do its work.  

