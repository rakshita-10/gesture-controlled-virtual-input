# gesture-controlled-virtual-input
A computer vision-based system that enhances accessibility by enabling gesture-controlled virtual mouse and keyboard input.
# Enhancing Accessibility with Gesture Controlled Virtual Input

## Description
This project focuses on enhancing accessibility by enabling users to control virtual mouse and keyboard operations using hand gestures. The system uses computer vision techniques to detect and interpret gestures, providing an alternative input method for users with physical disabilities.

## Features
- Gesture-based mouse movement
- Virtual mouse click and scrolling
- Gesture-controlled virtual keyboard input
- Real-time hand tracking

## Technologies Used
- Python
- OpenCV
- MediaPipe
- NumPy

## How It Works
The system captures live video input through a camera, detects hand landmarks, and maps recognized gestures to mouse and keyboard actions.

## Installation
```bash
git clone https://github.com/your-username/gesture-controlled-virtual-input.git
cd gesture-controlled-virtual-input
pip install -r requirements.txt
python main.py
