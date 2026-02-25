# Real-Time Vision & Manual Work Guidance

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Python](https://img.shields.io/badge/Python-3.11%2B-blue.svg)
![OpenCV](https://img.shields.io/badge/Vision-OpenCV-green.svg)

## 📖 Overview
The **Real-Time Vision & Manual Work Guidance** project is an AI physical coaching platform that uses real-time computer vision to monitor manual labor techniques (e.g., warehouse lifting, assembly lines) and provides instantaneous structural, ergonomic, and safety feedback.

## ✨ Key Features
- **Real-Time Pose Estimation:** Tracks skeletal joints frame-by-frame to calculate spine angles and joint strain.
- **Edge-Compute Optimized:** Lightweight models capable of running directly on factory floor localized hardware or smart-glasses.
- **Auditory & Visual Feedback:** Issues immediate corrections ("Bend your knees", "Straighten back") via connected headsets or displays.
- **Safety Compliance Logs:** Aggregates ergonomic scores over time to help EHS managers identify high-risk repetitive tasks.

## 🏗 System Architecture
```mermaid
graph TD
    A[Camera Feed] --> B[Frame Processing Buffer]
    B --> C[Pose Estimation Model]
    C --> D[Ergonomic Heuristics Ruleset]
    D -->|If Violation| E[Feedback Generator]
    E --> F[Audio/Visual Output]
```

## 📂 Repository Structure
- `ai_engine/`: Vision models (e.g., YOLO, MediaPipe wrappers) and ergonomic heuristics.
- `backend/`: WebSocket server for streaming frames and returning feedback overlays.
- `infra/`: NVIDIA runtime optimized Dockerfiles.

## 🚀 Getting Started

### Local Development
1. Clone the repository and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. *(Optional)* Ensure your webcam is accessible to the environment.
3. Start the WebSockets streaming backend:
   ```bash
   uvicorn backend.main:app --host 0.0.0.0 --port 8000
   ```

## 🛠 Known Issues
- Improve low-light computer vision confidence.

## 🤝 Contributing
Contributions regarding model quantization for edge-devices and expanded heuristic rule sets are welcome.

## ?? Future Roadmap & Enhancements
- **IoT Wearable Integration**
- **Multi-person tracking**
