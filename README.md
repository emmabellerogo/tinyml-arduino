# TinyML on an Arduino

**Three small neural networks, trained in TensorFlow, shrunk with TensorFlow Lite, and run on an Arduino Nano 33 BLE Sense.**

Team coursework at Grand Canyon University (CST-440) by Josh Nelson, Emma Rogoveanu, Andru Tjalas and Martin Battu

| Project | What it does | Result |
|---|---|---|
| [Hand gestures](Project4) | Classifies like, dislike and rock from a 64×64 grayscale image of hand landmarks | **99.26%** test accuracy on 7,269 samples, **11.6 KB** INT8 model |
| [Keyword spotting](Project2) | Listens for spoken words: stop, left, right, three, cat, bird, plus silence and unknown | **92.13%** test accuracy, about 28 KB TFLite model |
| [Unit circle](Project1) | Small network that predicts sin(x) and cos(x) | Mean absolute error 0.028 (sin) and 0.045 (cos) |

**My part:** YOUR PART (one or two honest sentences)

## Project 4: Hand gesture recognition
- **Data:** HaGRID hand-gesture annotations. A MediaPipe hand-landmark check runs before inference, so the model only sees frames that contain a hand.
- **Model:** a tiny CNN trained in TensorFlow and INT8-quantized with TensorFlow Lite (`gesture_project/src/hagrid_tiny_64_gray_int8.tflite`).
- **Firmware:** C++ with PlatformIO (`gesture_project/`).
- **Write-up:** [`Gesture_Detection_Report.ipynb`](Project4/Gesture_Detection_Report.ipynb).

## Project 2: Speech keyword spotting
- **Pipeline:** audio capture, MFCC features (49 × 13), a small depthwise-separable CNN, then a decision on the board.
- **Data:** the Google Speech Commands dataset.
- **Code:** training scripts in [`training/`](Project2/training) (preprocess, train, convert) and firmware in [`WakeWord/`](Project2/WakeWord). Background notes are in [`SpeecKeyword.md`](Project2/SpeecKeyword.md).

## Project 1: Unit circle
- A network trained on evenly spaced angles from -1.1π to π, quantized, and run on the Nano (`UnitCircle/`).
- Error analysis, including edge cases and a tan(x) comparison, is in the CSV files and in [`ML-on-Microcontroller.ipynb`](Project1/ML-on-Microcontroller.ipynb).

## Run it
Each project has its own `platformio.ini`. Open the project folder in VS Code with the PlatformIO extension, plug in the Nano 33 BLE Sense, then Build and Upload. The training scripts need Python with the packages in each `requirements.txt`.
