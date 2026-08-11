# Human Activity Recognition
# Human Activity Recognition

A Python-based **Human Activity Recognition (HAR)** project that uses a pre-trained Deep Learning model and OpenCV to detect human activities from video or webcam input.

## Features

* Real-time activity recognition using webcam
* Supports video file input
* Uses 16 consecutive frames for prediction
* OpenCV DNN-based inference
* Optional GPU acceleration using CUDA

## Technologies

* Python
* OpenCV
* NumPy
* Imutils
* Deep Learning / OpenCV DNN

## Project Structure

```text
Human_Activity_Recognition_Project-main/
├── HAR.py
├── HARDe.py
├── Actions.txt
└── README.md
```

## Installation

```bash
git clone https://github.com/Chanchal14-creator/Human_Activity_Recognition_Project-main.git
cd Human_Activity_Recognition_Project-main
pip install numpy opencv-python imutils
```

## Usage

Run with webcam:

```bash
python HAR.py --model path/to/model.onnx --classes Actions.txt
```

Run with a video:

```bash
python HAR.py --model path/to/model.onnx --classes Actions.txt --input video.mp4
```

Press **Q** to exit.

## Author

**Chanchal Baghel**

[GitHub](https://github.com/Chanchal14-creator)
