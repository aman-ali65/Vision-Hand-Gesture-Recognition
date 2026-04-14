<div align="center">

# Vision Hand Gesture Recognition

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web_App-000000?logo=flask&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-5C3EE8?logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand_Tracking-FF6F00)

</div>

Real-time hand gesture recognition project that combines Flask, OpenCV, and MediaPipe to detect hand landmarks, count fingers, and classify simple gestures directly from a webcam stream.

## Why This Project Exists

This project is a practical computer vision demo built for learning and showcasing how webcam input can be transformed into meaningful real-time gesture data. It is useful for beginners exploring AI interfaces, CV pipelines, and human-computer interaction ideas.

## What It Can Do

- Stream webcam frames inside a Flask web page.
- Detect a hand and draw landmark connections in real time.
- Count visible fingers from tracked landmarks.
- Classify simple gestures such as fist, peace sign, open hand, and thumbs up.
- Display gesture feedback live on top of the video feed.

## Tech Stack

- Python
- Flask
- OpenCV
- MediaPipe Tasks API
- HTML templates

## Project Structure

```text
Hand Gesture -openCV/
├── app.py
├── gesture_classifier.py
├── hand_landmarker.task
├── requirements.txt
└── templates/
    └── index.html
```

## Run Locally

```bash
python -m venv .venv
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000/` in your browser.

## Core Workflow

1. The app opens the webcam.
2. MediaPipe extracts hand landmarks for each frame.
3. Custom logic in `gesture_classifier.py` counts fingers and labels gestures.
4. The processed frame is streamed back to the browser with overlays.

## Good Use Cases

- Learning real-time computer vision
- Gesture-controlled UI experiments
- MediaPipe practice projects
- Student AI and CV lab demonstrations

## Future Improvements

- Support left-hand and right-hand orientation separately
- Add more gesture classes
- Save predictions to logs or analytics
- Improve UI with recording and screenshot support

## Notes

- A working webcam is required.
- The `hand_landmarker.task` model file must stay in the project root.
