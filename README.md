# AUTOTIC-XO: An AI-Powered, Interactive Projected Tic-Tac-Toe with Computer Vision

AUTOTIC-XO is a touchless, hybrid physical-digital Human-Computer Interface (HCI) framework that transforms any flat tabletop into a highly responsive, interactive gaming surface. By coordinating real-time optical sensing with downward digital projection, the system bridges the tangible nature of classic tabletop games with advanced machine learning and computer vision processing—completely eliminating the need for physical controllers, buttons, or mouse inputs.

Designed and deployed as an exhibit-ready prototype for a Computer Engineering capstone project, this platform is optimized for low-latency responsiveness and extreme stability in crowded public environments.

---

## Technical Features

* **Touchless Gestural Control:** Leverages 21-point kinematic skeletal hand tracking to map physical gestures onto a digital plane without touching a screen.
* **Fabric Spectrum Color Segmentation:** Features a strict HSV (Hue, Saturation, Value) masking engine that identifies uniquely color-coded input markers (Red and Blue gloves) while rejecting skin tones and shifting ambient shadows.
* **4-Point Homography Perspective Warping:** Mathematically stretches and "flattens" angled, distorted overhead camera feeds into a perfectly aligned 2D square canvas.
* **Adaptive Exhibit Safety Filtering:** Uses structural contour area calculations (size dominance) and turn-based logic to lock the tracking cursor exclusively onto the active player, ignoring bystander and crowd interference (handles up to 10 hands concurrently).
* **Deliberate Intent Gesture Trigger:** Enforces an open-palm gesture filter for menu navigation and board interaction to eliminate accidental movements, featuring a 1.5-second "hover-to-click" confirmation loop.
* **Flexible Board Archetypes:** Renders standard 3x3, advanced 4x4, and unique Pyramid-style grid environments dynamically.
* **Optimal Strategic AI Engine:** Implements a recursive Minimax algorithm featuring alpha-beta pruning constraints to offer scalable, challenging solo gameplay (Easy and Hard difficulties).
* **Hardware Calibration Overrides:** Provides real-time 180° rotation software triggers via keyboard hotkeys ('I' for image inversion) to simplify physical overhead chassis mounting setups.
* **Multisensory Feedback Loop:** Delivers immediate auditory confirmation sound cues alongside particle-driven, physics-based fireworks visual celebrations for end-game states.

---

1. **Input Acquisition:** An overhead camera continually stream-captures real-time physical tabletop data.
2. **Vision & Kinematics Processing:** OpenCV filters visual noise through morphological opening and processes color masks. Simultaneously, MediaPipe extracts joint coordinate data.
3. **Spatial Transformation:** Homography coordinate transformation maps the real-world spatial positioning coordinates directly onto the software grid matrix array.
4. **Game State Evaluation:** Pygame validates turns, processes active hover selection thresholds, handles single-player AI counter-moves via Minimax, and computes win/tie evaluations.
5. **Projection Output Loop:** The computer streams graphical adjustments back to a downward-facing digital projector, completing a continuous interactive loop.

---

## Tech Stack

* **Language:** Python
* **Computer Vision & Tracking:** OpenCV (`opencv-python`), MediaPipe
* **Mathematical Processing:** NumPy
* **Graphics & Audio Engine:** Pygame

---

## Getting Started

### Prerequisites
* Ensure you have a downward-facing 4k webcam and projector setup securely mounted above a flat projection surface.
* Ensure to have MS Visual Studio Code installed in your device.

### Install this in your VS CODE
```bash
pip install opencv-python pygame numpy mediapipe
```

## File
Get it here:
[AUTOTIC-XO 1.0] (https://github.com/Hexon-Prime/autotic-xo_capstone/releases/tag/v1.0)

## AUTHORS

* **CADALIN, HENRY ALBERT A.** - University of Cebu Main
* **CARAS, LEEXER GEIAN R.** - University of Cebu Main
