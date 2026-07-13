# ✋ Hand Shape Studio

An interactive computer vision application that allows users to create, manipulate, resize, and rotate virtual shapes using only hand gestures captured through a webcam.

Built with OpenCV and MediaPipe, the project demonstrates real-time hand tracking, gesture recognition, and intuitive human-computer interaction without requiring specialized hardware.

---

## Features

- Real-time hand tracking
- Gesture-based shape creation
- Drag-and-drop interaction
- Two-hand resizing
- Two-hand rotation
- Dynamic color selection
- Interactive HUD
- Multi-shape workspace

---

## Demo

(Add a GIF or screenshot here)

---

## Technologies

- Python
- OpenCV
- MediaPipe
- NumPy

---

## How It Works

The application continuously detects hand landmarks using MediaPipe's hand-tracking model.

### One-Hand Gestures
- Pinch to create a shape
- Pinch existing shapes to drag them
- Release to drop

### Two-Hand Gestures
- Resize by changing the distance between hands
- Rotate by twisting both hands
- Move both hands together to reposition the object

Gesture recognition is normalized using hand size, allowing interactions to remain consistent regardless of the user's distance from the camera.

---

## Installation

```bash
pip install opencv-python mediapipe numpy
```

---

## Running

```bash
python hand_shape_studio.py
```

---

## Project Structure

```
hand_shape_studio.py
README.md
requirements.txt
```

---

## Future Improvements

- Additional gesture vocabulary
- Polygon editing
- Undo/Redo support
- Saving and loading projects
- Physics-based interactions
- Multi-user collaboration

---

## Concepts Demonstrated

- Computer Vision
- Human-Computer Interaction
- Gesture Recognition
- Object-Oriented Programming
- Geometry & Transformations
- Real-Time Image Processing
