# Hand Gesture Detection Projects

This project is a collection of MediaPipe-based hand gesture demos built in a Jupyter notebook. It uses computer vision and real-time hand landmark detection to recognize finger positions and trigger actions such as finger counting, mouse control, and system volume control.

## Project Overview

The notebook includes three practical examples:

- Finger counting with hand landmarks
- Mouse control using the index finger
- Volume control with hand gestures

These experiments are implemented with:

- Python
- OpenCV
- MediaPipe
- NumPy
- PyAutoGUI
- PyCaw (Windows volume control)

## Files in this Project

- `Hand_detector_Project.ipynb` — main notebook containing the gesture demos
- `README.md` — project documentation

## Requirements

Before running the project, make sure you have:

- Python 3.9 or newer
- A webcam connected to your device
- A working Jupyter environment or VS Code with Python support

## Installation

Open a terminal in the project folder and install the required dependencies:

```bash
pip install opencv-python mediapipe pyautogui numpy
```

If you want to run the volume control demo as well, also install:

```bash
pip install pycaw comtypes
```

## Getting Started

1. Open the notebook in Jupyter Notebook or VS Code.
2. Run the cells in order.
3. Allow access to your webcam when prompted.
4. Press `Esc` to exit any live webcam demo.

## Demo 1: Finger Counter

This part of the notebook:

- Detects the user’s hand in real time
- Tracks hand landmarks
- Counts raised fingers based on landmark positions
- Draws the hand skeleton on the webcam feed

## Demo 2: Hand-Controlled Mouse

This demo allows the user to:

- Move the mouse with the index finger
- Left-click by pinching the thumb and index finger together
- Control the cursor smoothly using normalized screen mapping

## Demo 3: Hand Gesture Volume Control

This demo uses hand gestures to:

- Detect finger spacing and hand motion
- Map the gesture to system audio volume changes
- Update the system volume using Windows audio APIs

> Note: The volume control example depends on Windows audio libraries and is most suitable for Windows systems.

## Model Download

The project uses MediaPipe’s hand landmark model, which is downloaded automatically when needed from Google’s MediaPipe model storage.

## Troubleshooting

### Webcam not detected

- Make sure no other application is using the camera
- Check that your webcam drivers are installed correctly
- Try restarting the notebook and rerunning the cells

### Missing dependencies

Run:

```bash
pip install -r requirements.txt
```

If there is no `requirements.txt`, install the packages listed above manually.

### MediaPipe model download fails

- Check your internet connection
- Try rerunning the cell that downloads the model
- Confirm that the model file is saved in the project folder

## Notes

This is an educational and experimental computer vision project. It demonstrates how gesture recognition can be used for human-computer interaction and is a useful starting point for more advanced AI or vision-based control systems.

## License

No explicit license file is included in this project, so it is best treated as a personal or educational project unless otherwise stated by the original author.
