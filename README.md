# 🛡️ Cheating Detection using Eye Tracking & Object Detection  
A real-time AI-powered proctoring system built using MediaPipe, YOLOv8, Random Forest Classifier, OpenCV, and a Streamlit interface. This project monitors a user during online examinations by tracking gaze direction, head pose, and detecting mobile phones, generating alerts such as “⚠ Not Looking at Screen”, “⚠ Mobile Detected”, and “⚠ Predicted Distraction” in real time.

## 🚀 Overview  
The system combines computer vision and machine learning to ensure fairness during online exams. MediaPipe is used for face mesh and eye tracking, YOLOv8 for mobile phone detection, Random Forest for distraction prediction, OpenCV for real-time processing, and Streamlit for a browser-based frontend that displays live video, predictions, and alerts.

## 🎯 Features  
- 👁️ Eye tracking using MediaPipe (iris position, gaze ratio, head pose).  
- 📱 Mobile phone detection using YOLOv8.  
- 🧠 Random Forest classifier predicting user focus or distraction (~92% accuracy).  
- 📷 Real-time monitoring at 20–25 FPS.  
- 🌐 Streamlit UI for in-browser testing and demos with webcam support and live alert overlays.

## 🛠️ Tech Stack  
Python 3.10+, MediaPipe, YOLOv8, OpenCV, Scikit-learn, Streamlit, Docker, Render.

## 🧩 System Architecture  
Webcam → MediaPipe Face Mesh → Gaze/Head Pose Extraction → YOLOv8 Phone Detection → Random Forest Classification → Streamlit Frontend (visual alerts + live feed)

## 📊 Model Details  
Dataset: 600 custom frames (Focused=0, Distracted=1).  
Training: RandomForestClassifier with 100 trees.  
Performance: ~92% accuracy, <0.5 sec latency, smooth CPU inference.

## 🧪 Performance Metrics  
Gaze detection accuracy: 95%  
Head pose stability: ±3°  
Phone detection confidence: >0.85  
Total accuracy: ~92%  
FPS: 20–25

## 🌐 Running the Streamlit Frontend  
streamlit run streamlit_app.py

## 🐳 Docker Deployment  
Build:  
docker build -t cheating-detection .

Run:  
docker run -p 8501:8501 cheating-detection

## ⚠️ Limitations  
Works for a single user, performance drops in low light, webcam quality matters, occasional false alerts, sensitive to environment changes.

## 🔮 Future Scope  
Multi-user support, deep-learning-based gaze tracking, emotion analysis, cloud dashboard for supervisors, edge-device deployment (Raspberry Pi/Jetson).



