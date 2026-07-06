# 🚗 Drowsiness Detection System

A real-time driver drowsiness and distraction detection system built with Python, OpenCV, and MediaPipe.
The system continuously monitors a driver’s facial landmarks to detect early signs of fatigue or distraction and sends real-time alerts to a Firebase-powered dashboard.

## ✨ Features

- **👁️ Real-Time Drowsiness Detection:** Calculates Eye Aspect Ratio (EAR) to detect closed or drooping eyes.
- **😮 Yawn Detection:** Uses Mouth Aspect Ratio (MAR) to identify yawning patterns.
- **🧭 Distraction Detection:** Estimates head pose to check if the driver is looking away from the road.
- **📊 Fatigue Scoring:** Computes a cumulative fatigue index using weighted event tracking.
- **☁️ Firebase Integration:** Sends real-time SOS alerts and GPS coordinates to a Flutter-based dashboard app.
- **🔊 Audible Alerts:** Plays warning tones and voice prompts such as “Wake up” or “Pay attention.”

## ⚙️ macOS Setup

### 1️⃣ Clone this repository
```bash
git clone <your-repository-url>
cd DriverDrowsiness
```

### 2️⃣ Set up a Virtual Environment (Recommended on macOS)
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3️⃣ Install dependencies
```bash
pip3 install -r requirements.txt
```
*(Ensure that requirements.txt lists all necessary libraries — OpenCV, Mediapipe, Firebase Admin SDK, etc.)*

*Note for Apple Silicon (M1/M2/M3) users: MediaPipe and OpenCV work well natively via pip, but ensure your `pip3` is up to date.*

### 4️⃣ Configure Firebase
- Create a new Firebase project in the Firebase Console.
- Go to **Project Settings → Service Accounts**.
- Click **“Generate new private key”** and download the `serviceAccountKey.json` file.
- Place it in the project’s root directory. *(This file is already ignored by .gitignore for security.)*

### 5️⃣ Grant Camera Permissions
On macOS, your terminal (e.g., Terminal, iTerm2, or VS Code) will prompt for Camera access the first time you run this script. Please grant it when asked, otherwise the script will not be able to capture video from your webcam.

## ▶️ Run the System

Ensure your webcam is active, then run:

```bash
python3 main.py
```

The program will start calibrating automatically and display live detection results.
Press **'q'** to safely exit the system.

## 🧠 Tech Stack

- **Language:** Python
- **Libraries:** OpenCV, Mediapipe, NumPy, PyAudio, Firebase Admin SDK
- **Cloud Backend:** Firebase Realtime Database
- **Front-End Dashboard:** Flutter (companion app)
- **Deployment Target:** macOS / Desktop / Laptop

## 🧩 Future Improvements

- Integration of ML-based fatigue classification model.
- Adaptive alert threshold based on driver profile.
- Cloud synchronization of driver logs and performance.

## 🏷️ Authorship & License

Developed and maintained by **Jaya Singh** (2026).

This project was originally designed, implemented, and published by Jaya Singh as part of AI-driven road safety research and hackathon development work.

Licensed under the [MIT License](LICENSE).
Any derivative or adapted work must include proper credit to the original author.

⭐ Star this repo if you find it useful or want to follow its future AI-based fatigue detection upgrades.
