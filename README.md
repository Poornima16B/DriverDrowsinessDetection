# Driver Drowsiness and Yawn Detection System

This project is a real-time driver drowsiness and yawn detection system built using Python, OpenCV, and Dlib. It monitors the driver's eyes and mouth to detect signs of fatigue or drowsiness and alerts the driver using a voice prompt if they are falling asleep or yawning excessively.

## How it Works

The system uses a webcam to capture video frames in real-time. It processes these frames using the following steps:
1. **Face Detection**: Uses OpenCV's Haar Cascade classifier (`haarcascade_frontalface_default.xml`) to detect faces in the video stream.
2. **Facial Landmark Detection**: Uses Dlib's pre-trained facial landmark detector (`shape_predictor_68_face_landmarks.dat`) to identify 68 specific points on the detected face, focusing on the eyes and mouth.
3. **Eye Aspect Ratio (EAR)**: Calculates the Eye Aspect Ratio to determine if the eyes are open or closed. If the EAR falls below a specific threshold for consecutive frames, a drowsiness alert is triggered.
4. **Yawn Detection**: Calculates the distance between the upper and lower lips. If the distance exceeds a certain threshold, a yawn alert is triggered.
5. **Voice Alerts**: Uses the `pyttsx3` library to provide audible voice alerts ("Wake up please" and "Take some fresh air") to the driver.

## Prerequisites

Make sure you have Python installed on your system. You will also need to install the following dependencies:

```bash
pip install opencv-python
pip install dlib
pip install scipy
pip install imutils
pip install numpy
pip install pyttsx3
```

*Note: Compiling `dlib` may require CMake and a C++ compiler installed on your system.*

## Project Structure

- `python drowniness.py`: The main Python script that runs the drowsiness detection algorithm.
- `haarcascade_frontalface_default.xml`: OpenCV's pre-trained Haar Cascade model for face detection.
- `shape_predictor_68_face_landmarks.dat`: Dlib's pre-trained model for locating 68 facial landmarks.

## Important Setup Note

Before running the script, you might need to update the file paths for the models in `python drowniness.py` (lines 91 and 92) to match their current location in your directory, or update the paths to be relative.

Currently, they are hardcoded as:
```python
detector = cv2.CascadeClassifier('...\\haarcascade_frontalface_default.xml')
predictor = dlib.shape_predictor('...\\shape_predictor_68_face_landmarks.dat')
```
For best compatibility, change them to relative paths if they are in the same folder as the script:
```python
detector = cv2.CascadeClassifier('haarcascade_frontalface_default.xml')
predictor = dlib.shape_predictor('shape_predictor_68_face_landmarks.dat')
```

## How to Run

To run the application, open your terminal or command prompt, navigate to the project folder, and execute the Python script:

```bash
python "python drowniness.py"
```

You can optionally specify the webcam index using the `-w` or `--webcam` argument (default is 0 for the primary webcam):

```bash
python "python drowniness.py" --webcam 0
```

Press `q` on your keyboard to quit the application and close the webcam window.
