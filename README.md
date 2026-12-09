## Aaditya Sabharwal

[Portfolio](https://aaditya0815.github.io/) · [LinkedIn](https://linkedin.com/in/aaditya-sabharwal-128a7322a) · [Email](mailto:aadicolumban@gmail.com)

Robotics & AI undergraduate at Thapar Institute of Engineering & Technology (TIET), working across autonomous robots, NVIDIA Jetson edge perception, predictive maintenance ML, and C++ / ROS 2 systems. Previously an R&D intern on autonomous UAV perception at **IoTechWorld Avigation** (2026) and mechanical/robotics intern at **ELC, TIET** (2025); currently building bench hardware and firmware for [PranaSense](https://github.com/Aaditya0815/pranasense-tactical-telemetry).

---

<table>
  <tr>
    <td width="33.3%" align="center" valign="top">
      <a href="https://github.com/Aaditya0815/satdog-quadruped-ros2">
        <img src="https://raw.githubusercontent.com/Aaditya0815/satdog-quadruped-ros2/main/docs/media/satdog_build.jpg" height="175" alt="SatDog 8-DOF Quadruped" />
      </a>
      <br/>
      <sub><a href="https://github.com/Aaditya0815/satdog-quadruped-ros2"><b>SatDog</b></a> — 8-DOF ROS 2 &amp; Orin quadruped</sub>
    </td>
    <td width="33.3%" align="center" valign="top">
      <a href="https://github.com/Aaditya0815/robominds-acoustic-patrol">
        <img src="https://raw.githubusercontent.com/Aaditya0815/robominds-acoustic-patrol/main/results/ros2/rviz_patrol_live.jpg" height="175" alt="RoboMinds Live RViz2 Patrol" />
      </a>
      <br/>
      <sub><a href="https://github.com/Aaditya0815/robominds-acoustic-patrol"><b>RoboMinds</b></a> — Acoustic fault patrol (ROS 2)</sub>
    </td>
    <td width="33.3%" align="center" valign="top">
      <a href="https://github.com/Aaditya0815/jet-engine-rul-prediction">
        <img src="https://raw.githubusercontent.com/Aaditya0815/jet-engine-rul-prediction/main/results/figures/FD004_regime_effect.png" height="175" alt="Jet Engine RUL Regime Normalization" />
      </a>
      <br/>
      <sub><a href="https://github.com/Aaditya0815/jet-engine-rul-prediction"><b>C-MAPSS RUL</b></a> — Condition-aware jet ML</sub>
    </td>
  </tr>
</table>

---

### Robotics, Autonomy & Edge AI

| Project | Overview | Stack & Result |
| :--- | :--- | :--- |
| [**satdog-quadruped-ros2**](https://github.com/Aaditya0815/satdog-quadruped-ros2) | 7.5 kg PLA-CF 8-DOF linkage-knee quadruped with closed-form IK, analytical 4-bar knee solver, Isaac Sim URDF parity, LiDAR obstacle gating (`/safety_stop`), and JetPack 6 CH341 kernel driver. | `ROS 2 Humble` · `Jetson Orin` · `ESP32` · `Isaac Sim` |
| [**jetson-uav-vio-tracker**](https://github.com/Aaditya0815/jetson-uav-vio-tracker) | Real-time FP16 TensorRT YOLOv8 detection (`113.1 ms → ~34 ms`, `3.3×` speedup), 8-state Kalman SORT / DeepSORT-lite tracking, WebGCS/RTSP click-to-lock, and MAVLink `BODY_NED` follow control on Nano & Orin — plus GPS-denied VIO RTH architecture (`Msg 180` closed-loop STROBE, `sqrtVINS`, EKF3 Z-inflation). | `TensorRT` · `GStreamer NVMM` · `ArduPilot` · `25.7 / 40.3 FPS` (`3.3x` speedup) |
| [**robominds-acoustic-patrol**](https://github.com/Aaditya0815/robominds-acoustic-patrol) | Non-contact acoustic predictive maintenance for rotating machinery paired with an autonomous Ignition Gazebo 6 inspection rover. Zero-label AdaBN domain adaptation + Grad-CAM harmonic verification. | `PyTorch` · `ROS 2` · `99.43%` acc · `9.12 MB` INT8 (`6.09 ms` CPU) |
| [**gesture-arm-ros2**](https://github.com/Aaditya0815/gesture-arm-ros2) | Solo 3-mode gesture-controlled UR5e simulation (TELEOP, 8-state AUTO FSM, E-STOP) using MediaPipe Pose & Hands over UDP, 8-pass iterative IK with `Rz(pi)` URDF fix, and 1€ adaptive filtering. *Individual Project · Best Project — Orangewood Labs.* | `ROS 2` · `MediaPipe` · `Python` · `RViz2` |

### Predictive Maintenance, Algorithms & Systems

| Project | Overview | Stack & Result |
| :--- | :--- | :--- |
| [**jet-engine-rul-prediction**](https://github.com/Aaditya0815/jet-engine-rul-prediction) | Leakage-free Remaining Useful Life pipeline on NASA C-MAPSS (`FD001–FD004`): K-Means operating-regime clustering (`silhouette 0.997`), 4-mode ablation, 5-fold `GroupKFold` CV, 15 `pytest` tests, and Streamlit triage app. | `Python` · `scikit-learn` · `Streamlit` · `-15.3%` FD004 RMSE · `86.8%` Alert Recall |
| [**drone-routing-engine**](https://github.com/Aaditya0815/drone-routing-engine) | Multi-agent UAV routing and temporal scheduling engine (*Goldman Sachs India Hackathon*): analytic circular & Liang-Barsky rectangular NFZ clipping, departure window scheduling, and mid-route battery charging. | `C++17` · `Computational Geometry` · `jsoncpp` |
| [**Autonomous-Vehicle-Braking-Analysis**](https://github.com/Aaditya0815/Autonomous-Vehicle-Braking-Analysis) | PELT / CUSUM change-point detection and unsupervised anomaly scoring (Isolation Forest, LOF, Z-Score) across 40,710 CAN-bus telemetry samples. | `Python` · `ruptures` · `scikit-learn` · `0.85 AUC` |

### Product Prototypes & Live Demos

- [**pranasense-tactical-telemetry**](https://github.com/Aaditya0815/pranasense-tactical-telemetry) · [**Live 3D Sim**](https://aaditya0815.github.io/pranasense-tactical-telemetry/) — Two-node high-altitude soldier readiness telemetry system (thoracic bioimpedance HAPE detection + Picatinny foregrip Simple Reaction Time). Interactive command dashboard and 3D hardware concepts live; bench hardware & firmware build in progress.
- [**applyos**](https://github.com/Aaditya0815/applyos) — Local-first internship discovery & cold-outreach workbench (`React 19`, `Express 5`, `SQLite`) pulling live Greenhouse/Lever/Ashby/SimplifyJobs ATS feeds, DNS MX contact mining, zero-key + multi-provider AI drafting (Gemini / Claude / Groq / Ollama), SMTP/OAuth2 PDF dispatch, 7-column Kanban, and 8 automated tests.
- [**plateview-ar-menu-demo**](https://github.com/Aaditya0815/plateview-ar-menu-demo) · [**Live 3D Demo**](https://aaditya0815.github.io/plateview-ar-menu-demo/) — Offline zero-dependency Three.js WebGL2 PBR dish renderer with lighting presets, plating SOP explode mode, and browser Table AR.

---

### Core Stack

- **Languages:** `C++17`, `Python`, `Embedded C`, `TypeScript / JavaScript`, `SQL`
- **Robotics & Edge AI:** `ROS 2 (Humble / Lyrical)`, `TensorRT`, `NVIDIA Jetson (Nano / Orin)`, `GStreamer NVMM`, `ArduPilot / MAVLink`, `OpenCV`, `Ignition Gazebo`, `Isaac Sim`
- **ML & Data:** `PyTorch`, `scikit-learn`, `NumPy / Pandas`, `Streamlit`, `ruptures`, `pytest`
- **Hardware & CAD:** `ESP32`, `SolidWorks (FEA)`, `PTC CREO`, `Eagle CAD (PCB)`
