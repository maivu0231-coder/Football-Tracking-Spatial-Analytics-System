[English](README.md) | [Tiếng Việt](README.vn.md)

# Football Analyst Project

A computer vision-based football match analysis system that detects and tracks players, referees, and the ball; assigns players to teams based on jersey colors; projects player positions onto a 2D pitch map; and calculates player speed, distance covered, and team ball possession statistics.

## Table of Contents

- [Football Analyst Project](#football-analyst-project)
  - [Table of Contents](#table-of-contents)
  - [Project Title](#project-title)
  - [Demo](#demo)
  - [Introduction](#introduction)
  - [Features](#features)
  - [System Architecture](#system-architecture)
    - [Current Pipeline (`main.py`)](#current-pipeline-mainpy)
    - [Experimental Approaches in `experiment/`](#experimental-approaches-in-experiment)
  - [Technologies Used](#technologies-used)
  - [Model \& Training](#model--training)
  - [Installation](#installation)
    - [Requirements](#requirements)
    - [Environment Setup](#environment-setup)
  - [Usage](#usage)
    - [1. Configure File Paths](#1-configure-file-paths)
    - [2. Run the Project](#2-run-the-project)
    - [3. Stub/Cache](#3-stubcache)
    - [4. Minimap Configuration](#4-minimap-configuration)
  - [Results \& Evaluation](#results--evaluation)
    - [1. Player Detection](#1-player-detection)
    - [2. Ball Detection](#2-ball-detection)
    - [3. Pitch Keypoint Detection](#3-pitch-keypoint-detection)
    - [4. Limitations](#4-limitations)
  - [Project Structure](#project-structure)
  - [References](#references)

## Project Title

**Football Analyst AI — Football Match Analysis and Visualization**

## Demo

The sample output video is available at `Outputs/Match_Video_R.mp4`.

The image below shows a frame extracted from the processed video:

![Demo Result](Images/image-1.png)

## Introduction

This project processes football match videos recorded by broadcast cameras. The system combines object detection, multi-object tracking across video frames, and football pitch landmark detection.

The detected pitch landmarks are matched with their corresponding coordinates on a standard football pitch to estimate a homography for each frame. This transformation allows the positions of players, referees, and the ball to be projected onto a minimap.

The resulting pitch coordinates, measured in meters, are also used to calculate player speed and total distance covered.

Camera panning, zooming, occlusion, perspective distortion, and keypoint detection quality can all affect the accuracy of the results. Therefore, minimap projections and physical measurements should be considered estimates that depend on video and model quality rather than absolutely accurate measurements.

## Features

- Detects and tracks players, referees, and the ball. Ball detection is handled by a dedicated model, with an interpolation step to estimate missing ball positions.
- Assigns players to two teams based on jersey color features.
- Detects football pitch keypoints/landmarks using a dedicated keypoint detection model.
- Estimates homography between detected landmarks and target pitch coordinates using landmark ID matching and RANSAC to reject outliers.
- Generates a 2D football pitch minimap, projects object positions onto it, and overlays a semi-transparent minimap onto the output video.
- Calculates player speed (km/h) and cumulative distance covered (m) using `position_pitch`. When homography cannot provide this coordinate, `position_transformed`, derived from `position_adjusted`, is used as a fallback in meters.
- Estimates ball possession duration for each team.
- Saves intermediate inference results as pickle stubs to accelerate subsequent runs when only visualization or analysis components are modified.

## System Architecture

### Current Pipeline (`main.py`)

```text
Input Video
   │
   ├─ Detector/Tracker ───────────────► Player, referee, and ball tracks
   ├─ Keypoint Model ─────────────────► Pitch landmarks for each frame
   ├─ TeamAssigner ───────────────────► Team labels / jersey colors
   ├─ Ball Interpolation ─────────────► More continuous ball trajectory
   ├─ CameraMovement (optical flow) ──► Camera displacement estimation
   ├─ MiniMap / Homography RANSAC ────► position_pitch and position_minimap
   ├─ ViewTransformer ────────────────► Fallback position_transformed from position_adjusted
   ├─ Measurement ────────────────────► Prioritizes position_pitch; falls back to position_transformed
   ├─ Ball Possession ────────────────► Ball possession statistics
   └─ Annotation ─────────────────────► Output video
```

The pipeline is executed through `main.py`, with detailed implementations organized into packages under `src/`.

When a sufficiently reliable homography cannot be estimated for a frame, the pipeline uses a fixed perspective transformation implemented in `experiment/View_Transform` to convert `position_adjusted` (pixel coordinates compensated for camera movement) into `position_transformed` (coordinates in meters).

The measurement module prioritizes `position_pitch` whenever available and only uses the fallback coordinates when necessary.

This fallback approach helps maintain measurements across frames where homography estimation fails. However, its accuracy depends on four fixed calibration points and may decrease when the camera angle changes.

### Experimental Approaches in `experiment/`

`experiment/View_Transform` and `experiment/Camera_movement` represent the **initial experimental approaches**, which are separate from the landmark-based minimap projection currently implemented in `src/Minimap`.

1. Use Lucas–Kanade optical flow to track features between consecutive frames.
2. Estimate camera displacement from optical flow, accumulate camera motion, and subtract it from object positions to compensate for camera movement.
3. Manually select **four fixed points in the video** (pixel coordinates corresponding to a specific camera view) and match them with the four corners of the target pitch region.
4. Calculate a homography using `cv2.getPerspectiveTransform` to transform pixel coordinates into pitch-plane coordinates.

This experimental approach depends on the four selected points and the camera angle. When the camera angle changes significantly, the fixed points no longer accurately represent the new frame. Therefore, this method should not be considered an adaptive homography solution for all frames.

## Technologies Used

- **Python**
- **OpenCV:** Video reading/writing, image processing, optical flow, and perspective transformations.
- **Ultralytics YOLO:** Inference for object detection and keypoint detection models.
- **PyTorch / Torchvision:** Model runtime.
- **NumPy, Pandas:** Coordinate processing and tracking data manipulation.
- **scikit-learn:** Jersey color clustering.
- **Supervision:** Object processing and tracking support (when enabled by the current configuration).

The required packages are listed in `requirements.txt`. The versions specified in the file represent minimum requirements. PyTorch and CUDA environments should be configured according to hardware compatibility.

## Model & Training

Model weights are stored in `src/Models/`, including files for ball/player detection and pitch keypoint detection, such as `balltracker.pt` and `downloaded_pitch.pt`.

The `Tracker` module is responsible for initializing the detection and ball models, while the keypoint model provides pitch landmarks for homography estimation.

## Installation

### Requirements

- Python 3.10–3.12 (preferably a version compatible with the installed PyTorch build).
- Windows, Linux, or macOS.
- NVIDIA GPU/CUDA (optional; CPU execution may be slower).
- Input video and model weight files located in `src/Models/`.

### Environment Setup

From the project root directory:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

Install PyTorch/Torchvision compatible with your CPU or CUDA version by following the official PyTorch installation guide. Then install the remaining dependencies:

```powershell
pip install -r requirements.txt
```

On Linux/macOS, activate the environment using:

```bash
source .venv/bin/activate
```

## Usage

### 1. Configure File Paths

Open `main.py` and check the following variables:

- `input_video_path`
- `output_video_path`
- `stub_path`
- `camera_stub_path`

The current paths in the file follow the parent directory structure `Personal_Project/Football_Analyst_Project/...`. If you run the project directly from its root directory or place it elsewhere, update the paths accordingly. For example:

```python
input_video_path = "Inputs/videomy.mp4"
output_video_path = "Outputs/Match_Video_R.mp4"
stub_path = "Stubs/stub_minimap_ball_v3.pkl"
camera_stub_path = "Stubs/camera_movement_stub.pkl"
```

Make sure that the `Outputs/` and `Stubs/` directories exist, the input video can be opened, and the model weight paths in `src/Tracker/Tracker.py` point to valid files.

### 2. Run the Project

```powershell
python main.py
```

The annotated video will be saved to the location specified by `output_video_path`.

### 3. Stub/Cache

In `main.py`, setting `use_stub=True` allows the pipeline to load previously cached results if the stub exists.

When changing the input video, model, inference parameters, or tracking logic, use a new stub path or set `use_stub=False` to regenerate the data.

Detection stubs and camera movement stubs are stored separately. Existing cached data may become incompatible with newer changes.

### 4. Minimap Configuration

Check `keypoint_to_target` and `target_points` in `src/Minimap/minimap.py` to ensure that model keypoints are correctly mapped to their corresponding pitch landmarks.

Do not add mappings based solely on keypoint ID order without verifying them against labeled images.

When there are insufficient reliable correspondences or inliers, the projection may retain the most recent homography for certain frames or fail to generate new positions. This limitation should be considered when evaluating the output.

## Results & Evaluation

The output video visualizes object tracking, team colors, the minimap, ball positions, and player speed/distance measurements, along with ball possession information when enabled.

`Outputs/Match_Video_R.mp4` is the sample processed video included in the project.

### 1. Player Detection

Evaluates the model's ability to detect players on images from the test dataset.

**Evaluation Metrics:**

| Metric | Result |
|---|---:|
| Precision | 0.9840 |
| Recall | 0.9730 |
| mAP@50 | 0.9730 |
| mAP@50-95 | 0.8207 |

**Visualization Results:**

![Confusion Matrix](Images/image-2.png)

![Evaluation Curves](Images/image-3.png)

### 2. Ball Detection

Evaluates the model's ability to detect the ball under different match conditions, particularly when the ball is small or appears far away from the camera.

**Evaluation Metrics:**

| Metric | Result |
|---|---:|
| Precision | 0.9771 |
| Recall | 0.5455 |
| mAP@50 | 0.7280 |
| mAP@50-95 | 0.3572 |

**Visualization Results:**

![Confusion Matrix](Images/image-4.png)

![Evaluation Curves](Images/image-5.png)

### 3. Pitch Keypoint Detection

Evaluates the model's ability to accurately identify keypoints on the football pitch.

These keypoints are used to calculate homography, transform coordinates from the original video into the football pitch plane, and construct the minimap.

**Evaluation Metrics:**

| Metric | Result |
|---|---:|
| Pose Precision | 0.9894 |
| Pose Recall | 1.0000 |
| Pose mAP@50 | 0.9950 |
| Pose mAP@50-95 | 0.7205 |

**Visualization Results:**

![Confusion Matrix](Images/image-6.png)

![Evaluation Curves](Images/image-7.png)

### 4. Limitations

The following limitations were identified through experimental evaluation:

- **Player Detection:** Players may be difficult to detect when they are occluded or appear far away from the camera.
- **Ball Detection:** The ball may be missed when moving rapidly, appearing very small, or being occluded.
- **Pitch Keypoint Detection:** Keypoint accuracy may be affected by camera angles, object occlusion, and image quality.

## Project Structure

```text
Football_Analyst_Project/
├── experiment/
│   ├── Camera_movement/       # Optical flow and camera movement estimation (initial experimental approach)
│   └── View_Transform/        # Homography based on 4 fixed point pairs (initial experimental approach)
├── Inputs/                    # Input videos
├── Outputs/                   # Processed videos and images
├── Stubs/                     # Pickle cache files for tracking and camera movement
├── src/
│   ├── Color_Analyst/         # Color analysis notebooks
│   ├── Constant/              # Project constants
│   ├── Distance_And_Velocity/ # Distance and speed calculation and visualization
│   ├── Minimap/               # Target pitch, keypoint mapping, homography, and minimap
│   ├── Models/                # Model weights (.pt)
│   ├── Team_Assigner/         # Team assignment based on jersey colors
│   ├── Tracker/               # Detection, tracking, and video annotation
│   └── Utils/                 # Coordinate and video utility functions
├── main.py                    # Main pipeline execution
├── requirements.txt           # Python dependencies
└── README.md
```

## References

- [Ultralytics Documentation](https://docs.ultralytics.com/)
- [OpenCV Documentation](https://docs.opencv.org/)
- [OpenCV: Optical Flow](https://docs.opencv.org/4.x/d4/dee/tutorial_optical_flow.html)
- [PyTorch Installation Guide](https://pytorch.org/get-started/locally/)
- [NumPy Documentation](https://numpy.org/doc/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [scikit-learn Documentation](https://scikit-learn.org/stable/)