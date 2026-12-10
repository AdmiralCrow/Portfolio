# Anthony Devesa
PhD Research, Florida International University — AI & Robotics

---

## Featured Projects

### Wayforge — Geolocation-to-Waypoint Motion Planning
GPS-to-waypoint coverage planning toolkit for aquatic robots. Downloads satellite imagery, segments navigable water from land (including dark/murky Everglades water), generates full-coverage paths using Spiral Spanning-Tree Coverage (STC), detects obstacles from satellite imagery, recommends the best robot (BlueROV or ASV), and exports ready-to-load Surveyor mission files. Supports multi-robot zone splitting and external georeferenced imagery (SkyFi, GeoTIFF, drone).

**Tech:** Python, GeoPandas, Contextily, OpenCV, SciPy, Shapely, QGroundControl WPL 110

<p align="center">
  <img src="images/wayforge/coverage_path_satellite.png" width="400" alt="STC coverage path on satellite imagery">
  &nbsp;&nbsp;
  <img src="images/wayforge/obstacle_detection.png" width="400" alt="Obstacle detection on satellite imagery">
</p>
<p align="center"><em>Spiral-STC coverage path on SkyFi satellite imagery (left) and automated boat/obstacle detection (right)</em></p>

Repo: [wayforge](https://github.com/AdmiralCrow/wayforge)

---

### BlueROV Control System
Complete Python control package for the BlueROV2 underwater vehicle. Includes GUI control panel with live camera feed, compass overlay, Ping360 scanning sonar display, YOLO visual tracking, heading hold, depth hold, and video recording. Deployed at Rickenbacker Marina and Morningside for field sonar mapping.

**Tech:** Python, OpenCV, PyMAVLink, GStreamer, bluerobotics-ping, YOLO

<p align="center">
  <img src="images/bluerov/gui_camera_sonar.png" width="500" alt="BlueROV GUI with camera and sonar">
</p>
<p align="center"><em>GUI control panel during field mission — underwater pillar on camera with simultaneous Ping360 sonar</em></p>

<p align="center">
  <img src="images/bluerov/ping360_sonar_scan.png" width="300" alt="Ping360 360-degree sonar scan">
</p>
<p align="center"><em>360-degree Ping360 sonar scan — Rickenbacker Marina</em></p>

Repo: [BlueRovControls](https://github.com/AdmiralCrow/BlueRovControls)

---

### UAS Control Interface — Parrot ANAFI (Duke XPrize)
Drone control GUI built for the XPrize rainforest competition. Provides object-avoidance guidance for less experienced pilots flying Parrot ANAFI drones in forest environments via Olympe/Sphinx. Includes FPV camera feed, gimbal control, and status messaging.

**Tech:** Python, Parrot Olympe, Sphinx Simulator

<p align="center">
  <img src="images/xprize_drone/anafi_control_gui.png" width="450" alt="ANAFI drone control GUI">
</p>
<p align="center"><em>Parrot ANAFI control interface — gimbal, FPV, takeoff/land, and status panel</em></p>

Repo: [DukeXPrizeAnafiGUI](https://github.com/AdmiralCrow/DukeXPrizeAnafiGUI)

---

### Shark Attack Geolocation Mapping
Data science project mapping global shark attack records using Google Maps Geolocation API. Geocodes attack locations, builds GeoDataFrames, and renders interactive Folium maps centered on Australia.

**Tech:** Python, Pandas, GeoPandas, Folium, Google Maps API

Repo: [Anthony_Portfolio](https://github.com/AdmiralCrow/Anthony_Portfolio/blob/projects/DSpr1_SharkAttacks.py)

---

### Scour Detection with Sonar & Camera ML *(Work in Progress)*
Sonar data processing for bridge and pile scour detection at Miami Marine Stadium. Processes Kongsberg M3 and ARIS acoustic recordings into measurable 2D images and pile detections using OpenCV line detection and YOLO11 oriented-box models. ROV camera segmentation via fine-tuned DeepLabV3 classifies underwater scenes into water, structure, seabed, and ROV regions.

**Tech:** Python, OpenCV, YOLO11, DeepLabV3, GCP Geolocation API, Folium, Tesseract OCR

<p align="center">
  <img src="images/scour_detection/kongsberg_sonar_raw.jpg" width="400" alt="Kongsberg sonar raw frame">
  &nbsp;&nbsp;
  <img src="images/scour_detection/kongsberg_line_detection.jpg" width="400" alt="Sonar with line detection overlay">
</p>
<p align="center"><em>Kongsberg M3 sonar frame — raw (left) vs. automated structure detection with measurements (right)</em></p>

<p align="center">
  <img src="images/scour_detection/kongsberg_yolo_detection.jpg" width="400" alt="YOLO oriented-box detections on sonar">
  &nbsp;&nbsp;
  <img src="images/scour_detection/metrics_sonar.png" width="400" alt="Sonar detection metrics">
</p>
<p align="center"><em>YOLO11 oriented-box structure detection (left) and pipeline metrics — 99% pile detection rate (right)</em></p>

Repo: [ScourDetection2026](https://github.com/AdmiralCrow/ScourDetection2026)

---

### Event-Triggered Coverage Planning for Environmental Sensing *(Published — IROS)*
Research implementation combining Spanning Tree Coverage (STC) with diffusion-informed refinement for environmental monitoring missions using towable sensing systems. Includes simulation environments, coverage planning algorithms, energy estimation, and drag force modeling for heterogeneous robot teams (UAV, ASV, AUV).

**Tech:** Python, NumPy, Matplotlib, GeoPandas, Contextily

<p align="center">
  <img src="images/coverage_planning/event_triggered_coverage.png" width="450" alt="Event-triggered coverage with diffusion">
</p>
<p align="center"><em>STC coverage path with event-triggered diffusion refinement — 64x64 grid, MAE 0.0</em></p>

Repo: [Large-Scale-Environmental-Understanding](https://github.com/AdmiralCrow/Large-Scale-Environmental-Understanding-with-Heterogeneous-Robotic-Teams)

---

### AI-Driven Heterogeneous Robot Teams for Infrastructure Resilience *(Work in Progress)*
Multi-robot collaboration framework for UAVs, ASVs, and AUVs to inspect critical infrastructure such as bridges. Integrates real-time federated learning for adaptive damage detection and 3D modeling via Structure-from-Motion for structural analysis.

Repo: [AI-driven-Heterogeneous-Robot-Teams](https://github.com/AdmiralCrow/AI-driven-Heterogeneous-Robot-Teams-for-Critical-Infrastructure-Resilience)

---

## Python Learning Projects

Pr1. [Tip Calculator](https://github.com/AdmiralCrow/Anthony_Portfolio/blob/projects/pr1_tip_calculator.py):
Built a tip calculator for the purpose of verifying the bill when split among a certain amount of people.

Pr2. [Treasure Chest Game](https://github.com/AdmiralCrow/Anthony_Portfolio/blob/projects/pr2_%20treasure_game): Made a decision based game, following flow chart provided [FlowChart](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1&title=Treasure%20Island%20Conditional.drawio#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1oDe4ehjWZipYRsVfeAx2HyB7LCQ8_Fvi%26export%3Ddownload)

Pr3. [PassWord Generator](https://github.com/AdmiralCrow/Anthony_Portfolio/blob/projects/pr3_PW%20Generator): Built a Password Generator.

Pr4. [HangMan Game](https://github.com/AdmiralCrow/Anthony_Portfolio/blob/projects/pr4_HangMan): HangMan Game.

Pr5. [BlackJack](https://github.com/AdmiralCrow/Anthony_Portfolio/blob/projects/pr5_BlackJack): BlackJack card game.
