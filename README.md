# CarbonLogic 🏃‍♂️🦾

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1.3-000000?style=for-the-badge&logo=flask&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.13-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-AI-4285F4?style=for-the-badge&logo=google&logoColor=white)
![YOLOv11](https://img.shields.io/badge/YOLOv11-Ultralytics-FF6F00?style=for-the-badge)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.6.1-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

**Real-Time Biomechanical Performance & Injury Prediction Platform for Para-Athletes**

*Synapse.AI Hackathon Submission — DTU*

</div>

---

## 🧠 Overview

**CarbonLogic** converts any standard 2D camera feed into a clinical-grade kinematic analysis lab — **no expensive motion capture hardware or wearable sensors required**. Built specifically for para-athletes using carbon-fiber prosthetic running blades, CarbonLogic combines cutting-edge computer vision, custom-trained object detection, and generative AI to deliver real-time biomechanical feedback that was previously only accessible in elite sports science laboratories.

The system tracks skeletal keypoints, detects prosthetic blades in-frame, computes joint angles, infers ground-reaction forces, and activates an AI coach powered by Google Gemini — all inside a lightweight Flask web application streamed over MJPEG.

---

## ✨ Core Features

### 🦴 Markerless Pose Estimation
- Uses **MediaPipe Pose** to extract 33 3D skeletal landmarks from raw video frames
- Calculates real-time **knee angles** (left & right) and **hip flexion angles** using 3-point vector geometry
- Works on live webcam streams and uploaded pre-recorded videos
- Annotates the live video feed with angle overlays and color-coded risk indicators (green = safe, red = risk)

### 🦿 Prosthetic Blade Detection (Custom YOLOv11)
- A **custom-trained YOLOv11-nano** model (`runs/detect/train/weights/best.pt`) detects carbon-fiber prosthetic running blades with bounding box visualization
- Trained on a curated Roboflow dataset of 128 annotated images with augmentation (flips, rotations, shear, brightness, blur)
- Single-class detector (`prosthetic_leg`) with a confidence threshold of 0.35
- Displays a prominent `NO PROSTHETIC DETECTED` warning banner when no blade is in frame

### 📈 Live Kinematic Telemetry Dashboard
- Real-time metrics polled via AJAX every 500ms from the `/get_metrics` endpoint
- Tracks and displays:
  - **Right Knee Angle** & **Left Knee Angle** (in degrees)
  - **Right Hip Angle** & **Left Hip Angle** (in degrees)
  - **Activity Classification** (Standing, Running, Long Jump, Vertical Jump) — inferred from hip trajectory buffering over 30 frames
- Metrics update live in the UI without page refresh

### 🤕 Injury Risk Prediction (ML Model)
- A **Scikit-Learn Random Forest Classifier** (`injury_model.pkl`) predicts injury risk at each video frame
- Input features: `Athlete_Speed_ms`, `Heart_Rate_bpm`, `Knee_Angle_deg`, `Prosthetic_Force_N`
- Trained on 10,000 rows of synthetically generated biomechanics data (`synthetic_biomechanics_data.csv`)
- Rule-based injury labeling:
  - **Rule 1**: Force > 1000 N AND Knee Angle < 110° → High Risk
  - **Rule 2**: Speed > 9.5 m/s AND Force > 1100 N → High Risk
  - ~5% label noise added for realistic generalization
- Flags exact video timestamps where injury risk is elevated

### 🤖 AI Coach (Google Gemini)
- Powered by the **Google Gemini API** (`gemini-3-flash-preview` model)
- Monitors knee compression in real-time: triggers if knee angle < 100° for ≥ 15 consecutive frames
- Generates ultra-short (≤ 5 words), punchy verbal cues optimized for an athlete mid-performance
- A 10-second cooldown prevents API flooding
- Runs in a dedicated background thread — never blocks the video feed

### 🎬 Video Upload & Post-Hoc Analysis
- Upload a recorded video for frame-by-frame biomechanical analysis
- Returns a rich JSON payload including:
  - Time-series arrays of knee angles, hip angles, injury risk flags, and estimated forces
  - Detected sport type (Long Jump vs. Sprint) based on hip displacement
  - Aggregate vitals (avg HR, blood pressure estimate, speed, max force, peak angles)
- AI Analyst provides a post-analysis insight and injury prevention tip via Gemini

### 🏥 Mock Sensor Framework
- A `MockSensorManager` simulates a hardware IMU/vitals sensor pipeline
- Surfaces a `WARNING: Vitals/IMU Hardware Not Detected` banner in the live feed when hardware is absent
- Designed as a plug-in point for future real sensor integration (IMU, force plates, heart rate monitors)

---

## 🏗️ Architecture

```
carbonlogic-prototype/
│
├── app.py                          # Main Flask application & all API routes
├── train_model.py                  # Train the Random Forest injury predictor
├── data_generator.py               # Synthetic biomechanics dataset generator
├── train_yolo.py                   # Fine-tune YOLOv11n on the prosthetic dataset
│
├── templates/
│   └── index.html                  # Full-stack frontend (HTML5, CSS3, Chart.js, JS)
│
├── cv_tracking/
│   └── skeleton_tracker.py         # Standalone skeleton tracking module
│
├── dataset_legs/                   # YOLOv11 training dataset (Roboflow export)
│   ├── data.yaml                   # Dataset config (1 class: prosthetic_leg)
│   ├── train/                      # Training images + labels
│   ├── valid/                      # Validation images + labels
│   └── test/                       # Test images + labels
│
├── runs/
│   └── detect/train/weights/
│       └── best.pt                 # Best YOLOv11 checkpoint (post-training)
│
├── injury_model.pkl                # Trained Random Forest model (joblib serialized)
├── yolo11n.pt                      # YOLOv11-nano pretrained base weights
├── synthetic_biomechanics_data.csv # Generated training dataset (10,000 rows)
├── requirements.txt                # Full pinned Python dependency list
└── .env                            # API keys (NOT committed to git)
```

---

## 🔬 Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python 3.10+, Flask 3.1.3 |
| **Computer Vision** | OpenCV 4.13, MediaPipe Pose |
| **Object Detection** | Ultralytics YOLOv11-nano (custom fine-tuned) |
| **Machine Learning** | Scikit-Learn 1.6.1 (Random Forest Classifier) |
| **Generative AI** | Google Gemini API via `google-genai` SDK |
| **Data** | NumPy, Pandas, joblib |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript, Chart.js |
| **Dataset Tooling** | Roboflow (annotation & augmentation) |
| **Hardware Acceleration** | Apple MPS (Metal Performance Shaders) for YOLO training |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or higher
- A working webcam (for live mode)
- macOS with Apple Silicon is recommended for YOLO training (MPS acceleration)
- A [Google Gemini API Key](https://aistudio.google.com/app/apikey)

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/carbonlogic-prototype.git
cd carbonlogic-prototype
```

### 2. Create & Activate a Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate   # macOS / Linux
# .\venv\Scripts\activate  # Windows
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

> **Note for Apple Silicon (M1/M2/M3):** The `requirements.txt` includes `mediapipe-silicon` which is optimized for the ARM architecture. If you are on an Intel Mac or Linux, replace it with `mediapipe`.

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```bash
GEMINI_API_KEY="your_google_gemini_api_key_here"
```

⚠️ **Never commit your `.env` file to version control.** It is already included in `.gitignore`.

### 5. Ensure the Trained Models Exist

The application requires two pre-trained model files at startup:

| File | Purpose |
|---|---|
| `injury_model.pkl` | Random Forest injury risk classifier |
| `runs/detect/train/weights/best.pt` | Fine-tuned YOLOv11 prosthetic detector |

If they are missing, follow the [Model Training](#-model-training) section below to regenerate them.

### 6. Run the Application

```bash
python app.py
```

The server starts on `http://localhost:8501`. Open this URL in your browser.

---

## 🏋️ Model Training

### Step 1: Generate the Synthetic Biomechanics Dataset

```bash
python data_generator.py
```

This creates `synthetic_biomechanics_data.csv` with 10,000 rows of simulated athlete data, including speed, heart rate, knee angles, prosthetic force, and binary injury risk labels.

### Step 2: Train the Injury Risk Classifier

```bash
python train_model.py
```

This trains a `RandomForestClassifier` on the generated CSV and saves the model to `injury_model.pkl`. Accuracy and a classification report are printed to the console.

### Step 3: Train the YOLOv11 Prosthetic Detector

Ensure the `dataset_legs/` directory is populated with the Roboflow dataset (train/valid/test splits + `data.yaml`).

```bash
python train_yolo.py
```

Training runs for 50 epochs on 640×640 images. On Apple Silicon, `device='mps'` is used for GPU acceleration. The best model weights will be saved to `runs/detect/train/weights/best.pt`.

---

## 🌐 API Reference

All endpoints are served by the Flask application running on port `8501`.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Renders the main dashboard UI |
| `GET` | `/video_feed` | MJPEG stream of the processed webcam feed |
| `GET` | `/get_metrics` | Returns current live biomechanical data as JSON |
| `POST` | `/upload_video` | Accepts a video file for full post-hoc analysis |
| `POST` | `/generate_video_insight` | Calls Gemini AI to generate a performance insight |
| `POST` | `/update_config` | Placeholder for future configuration updates |

### `GET /get_metrics` — Response Example

```json
{
  "right_knee": "142°",
  "left_knee": "138°",
  "right_hip": "167°",
  "left_hip": "164°",
  "activity": "Running"
}
```

### `POST /upload_video` — Response Example

```json
{
  "sport": "Long Jump",
  "times": [0.1, 0.2, 0.3],
  "knee_angles": [155.2, 148.7, 112.3],
  "hip_angles": [170.1, 165.4, 140.0],
  "risks": [0, 0, 1],
  "forces": [1200.5, 1800.2, 6200.7],
  "vitals": {
    "hr": 165,
    "bp": "143/90",
    "speed": 9.3,
    "force": 3067,
    "temp": 37.2,
    "max_knee": 168,
    "max_hip": 175
  },
  "status": "success"
}
```

---

## 🗂️ Dataset

The YOLO prosthetic detection dataset was sourced from Roboflow Universe:

- **Source**: [Roboflow Universe — my-first-project-sbinz v2](https://universe.roboflow.com/sundarams-workspace/my-first-project-sbinz/dataset/2)
- **License**: CC BY 4.0
- **Images**: 128 annotated source images, augmented to a larger training set
- **Augmentations**: Horizontal flip (50%), random crop (0–15%), rotation (±15°), shear (±15°), brightness (±20%), exposure (±25%), Gaussian blur (0–2px)
- **Format**: YOLOv11 annotation format, 640×640 resolution

---

## ⚙️ Configuration

### Key Parameters in `app.py`

| Parameter | Default | Description |
|---|---|---|
| `YOLO confidence threshold` | `0.35` | Min detection confidence for prosthetic detection |
| `AI Coach cooldown` | `10.0 sec` | Minimum time between Gemini API calls |
| `Bad frame threshold` | `15 frames` | Consecutive bad-form frames before AI triggers |
| `Knee angle danger zone` | `< 100°` | Knee angles below this are flagged as over-compressed |
| `Activity buffer size` | `30 frames` | Rolling window for hip-based activity classification |
| `Video frame sampling` | `every 3rd frame` | Frame skip during video upload processing |
| `Flask port` | `8501` | HTTP port the application listens on |

### Activity Classification Logic

The system classifies movement in real-time by buffering 30 frames of right-hip position and computing displacement:

| Condition | Classification |
|---|---|
| `dy > 0.08` AND `dx > 0.05` | Long Jump |
| `dy > 0.08` only | Vertical Jump |
| `dx > 0.05` only | Running |
| Neither | Standing |

---

## 🔮 Future Roadmap

- [ ] **Real Hardware Integration** — Connect actual IMU sensors and force plates to replace mock sensor data
- [ ] **Multi-Athlete Tracking** — Scale YOLO + MediaPipe pipeline to track multiple athletes simultaneously
- [ ] **Session History & Analytics** — Persist session data to a database for longitudinal tracking and trend analysis
- [ ] **Mobile App** — Native iOS/Android companion app for field-side coaching
- [ ] **WebSocket Streaming** — Replace MJPEG + polling with WebSocket for lower latency telemetry
- [ ] **Voice Coaching** — Text-to-speech integration so AI coaching cues are spoken aloud in real-time
- [ ] **3D Kinematic Visualization** — Render the MediaPipe skeleton in 3D using Three.js

---

## 🤝 Contributing

This project was built as a hackathon submission. Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/AmazingFeature`
3. Commit your changes: `git commit -m 'Add some AmazingFeature'`
4. Push to the branch: `git push origin feature/AmazingFeature`
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

The YOLO training dataset is licensed under **CC BY 4.0** via Roboflow Universe.

---

## 🙏 Acknowledgements

- [MediaPipe](https://mediapipe.dev/) — Google's cross-platform ML solutions for live media
- [Ultralytics YOLOv11](https://github.com/ultralytics/ultralytics) — State-of-the-art real-time object detection
- [Roboflow](https://roboflow.com/) — Dataset annotation and augmentation platform
- [Google Gemini](https://deepmind.google/technologies/gemini/) — Multimodal generative AI powering the AI Coach
- [Scikit-Learn](https://scikit-learn.org/) — Machine learning in Python
- **Synapse.AI Hackathon — DTU** — For the opportunity to build this

---

<div align="center">
  <strong>Built with ❤️ for para-athletes everywhere.</strong>
</div>