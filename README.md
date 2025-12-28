Hand Tracking with OpenCV and MediaPipe
A high-performance Python application that performs real-time hand landmark detection and skeletal tracking. This project utilizes Google's MediaPipe framework to identify and track 21 specific 3D landmarks on a user's hand via a standard webcam.

🚀 Features
Real-time Detection: Process video frames at high FPS using optimized Computer Vision pipelines.

21-Point Skeletal Mapping: Precise tracking of the wrist and all finger joints.

Multi-Hand Support: Configured to detect and track up to two hands simultaneously.

Visual Feedback: Real-time rendering of connections and landmark points with a live FPS counter.

🛠 Tech Stack
Python 3.x

OpenCV: For video stream capture and image processing.

MediaPipe: For the machine learning inference pipeline.

📦 Installation & Setup
Clone the repository:

Bash
git clone https://github.com/your-username/hand-tracking-opencv.git
cd hand-tracking-opencv
Create a virtual environment (Recommended):

Bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
Install dependencies: The project requires opencv-python and mediapipe. These are listed in the requirements.txt file.

Bash
pip install -r requirements.txt
💻 Usage
Run the main script to launch the webcam interface:

Bash
python main.py
Press 'q' to exit the application.

🔍 Landmark Reference
The model maps 21 distinct points on the hand. These landmarks are crucial for gesture recognition, sign language translation, or virtual mouse control.

Index Range	Finger
0	Wrist
1–4	Thumb
5–8	Index Finger
9–12	Middle Finger
13–16	Ring Finger
17–20	Pinky