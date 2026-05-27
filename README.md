# Hand Gesture Recognition

A Python-based computer vision project that recognizes hand gestures from a webcam feed using MediaPipe hand landmarks and a trained scikit-learn SVM model.

## Overview

This repository contains a simple hand gesture recognition workflow:

- capture hand images from a webcam
- extract 21 hand landmarks with MediaPipe
- convert landmarks into tabular training data
- train an SVM classifier in a Jupyter notebook
- run real-time gesture prediction with the saved model

The project appears to be focused on static hand signs rather than continuous gesture sequences.

## What The Project Does

The main application opens the default webcam, detects a single hand in each frame, extracts 63 numeric landmark values (x, y, z for 21 points), and uses a pre-trained `model.pkl` file to predict the gesture class. The predicted label is drawn directly on the video frame.

The repository also includes helper scripts to:

- collect raw webcam images into a `DATASET/` folder
- convert dataset images into a `dataset.csv` file of landmark features
- experiment with hand landmark detection in isolation
- train and export the classifier from `train.ipynb`

## Key Features

- Real-time webcam-based gesture prediction
- MediaPipe hand landmark extraction
- Classical machine learning pipeline using scikit-learn
- Dataset image collection script for custom samples
- CSV generation from captured images
- Training notebook for model fitting and evaluation

## Tech Stack

- Python
- OpenCV
- MediaPipe
- scikit-learn
- pandas
- NumPy
- seaborn
- Jupyter Notebook

## Project Structure

```text
.
|-- get_image.py            # Captures webcam frames into DATASET/<class>/
|-- get_data.py             # Extracts hand landmarks from images into dataset.csv
|-- hands_gesture_recog.py  # Main real-time gesture recognition script
|-- model.pkl               # Saved SVM model used by the main app
|-- requirements.txt        # Python dependencies
|-- test_mediapipe.py       # Webcam demo for visualizing MediaPipe hand tracking
|-- train.ipynb             # Notebook for training and evaluating the SVM model
|-- README.md
|-- .gitignore
```

## Recognized Classes

The checked-in `model.pkl` currently contains the following class labels:

- `1`
- `2`
- `3`
- `4`
- `5`
- `iloveu`

## Installation

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd hand-gesture-recognition
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows:

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

## How To Run

### Real-time gesture recognition

```bash
python hands_gesture_recog.py
```

This script:

- opens the default webcam
- extracts MediaPipe hand landmarks from each frame
- loads `model.pkl`
- predicts the gesture class
- overlays the predicted label on the video window

Press `q` to quit.

### Test MediaPipe hand tracking only

```bash
python test_mediapipe.py
```

This is useful for verifying that webcam access and hand landmark detection work before running the classifier.

### Capture dataset images

```bash
python get_image.py
```

By default, this script saves frames under:

```text
DATASET/iloveu/
```

It captures frames from the webcam and saves every fifth frame until you quit or the capture limit is reached.

### Generate training CSV data

```bash
python get_data.py
```

Expected dataset layout:

```text
DATASET/
|-- class_1/
|   |-- image1.png
|   `-- ...
|-- class_2/
|   |-- image1.png
|   `-- ...
```

This script creates:

- `dataset.csv`

### Train or retrain the model

Open `train.ipynb` in Jupyter and run the notebook cells to:

- load `dataset.csv`
- split features and labels
- train an RBF-kernel SVM
- evaluate predictions
- save the trained model back to `model.pkl`

## Example Usage

1. Install dependencies.
2. Run `python test_mediapipe.py` to confirm your webcam and hand tracking work.
3. Run `python hands_gesture_recog.py`.
4. Show one of the trained hand signs to the webcam.
5. Read the predicted class label displayed on the video feed.

## Configuration Notes

There is no environment-variable based configuration in the current codebase.

A few values are hard-coded in the scripts:

- `get_image.py` saves images to the `iloveu` class folder by default.
- `hands_gesture_recog.py` loads `model.pkl` from the project root.
- MediaPipe detection confidence values are defined directly in the scripts.

## Output

Depending on which script you run, the project can generate:

- a live webcam window with the predicted gesture label
- a `DATASET/` directory of captured images
- a `dataset.csv` file containing landmark features and labels
- an updated `model.pkl` after training

## Assumptions And Notes

- The repository includes a trained `model.pkl`, but the training dataset itself is not included.
- `DATASET/` and `dataset.csv` are expected to be generated locally if you want to collect new samples or retrain the model.
- The training notebook uses an SVM classifier from scikit-learn.
- The checked-in model was serialized with an older scikit-learn version, so newer environments may show a compatibility warning when loading `model.pkl`. If that happens, retraining the model in your current environment is the safest fix.
- The project processes one hand at a time in the main recognition workflow.

## Future Improvements

- Add command-line arguments for dataset class names and file paths
- Move repeated landmark extraction logic into a shared utility module
- Add better error handling when no hand is detected
- Include sample dataset documentation or a small demo dataset
- Save training metrics and confusion matrix outputs automatically
- Add a proper inference script structure with functions and a main guard

## License

No license file is currently included in this repository.

If you plan to publish or share the project publicly, consider adding a license such as MIT, Apache-2.0, or GPL, depending on your intended usage.
