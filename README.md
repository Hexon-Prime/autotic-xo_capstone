# AUTOTIC-XO: An AI-Powered, Interactive Projected Tic-Tac-Toe with Computer Vision

AUTOTIC-XO is a touchless, hybrid physical-digital Human-Computer Interface (HCI) framework that transforms any flat tabletop into a highly responsive, interactive gaming surface. By coordinating real-time optical sensing with downward digital projection, the system bridges the tangible nature of classic tabletop games with advanced machine learning and computer vision processing completely eliminating the need for physical controllers, buttons, or mouse inputs.

Designed and deployed as an exhibit-ready prototype for a Computer Engineering capstone project, this platform is optimized for low-latency responsiveness and extreme stability in crowded public environments.

# Key Technical Features

> Touchless Gestural Control: Leverages 21-point kinematic skeletal hand tracking to map physical gestures onto a digital plane without touching a screen.
> Fabric Spectrum Color Segmentation: Features a strict HSV (Hue, Saturation, Value) masking engine that identifies uniquely color-coded input markers (Red and Blue gloves) while rejecting skin tones and shifting ambient shadows.
> 4-Point Homography Perspective Warping: Mathematically stretches and "flattens" angled, distorted overhead camera feeds into a perfectly aligned 2D square canvas.
> Adaptive Exhibit Safety Filtering: Uses structural contour area calculations (size dominance) and turn-based logic to lock the tracking cursor exclusively onto the active player, ignoring bystander and crowd interference (handles up to 10 hands concurrently).
> Deliberate Intent Gesture Trigger: Enforces an open-palm gesture filter for menu navigation and board interaction to eliminate accidental movements, featuring a 1.5-second "hover-to-click" confirmation loop.
> Flexible Board Archetypes: Renders standard $3\times3$, advanced $4\times4$, and unique Pyramid-style grid environments dynamically.
> Optimal Strategic AI Engine: Implements a recursive Minimax algorithm featuring alpha-beta pruning constraints to offer scalable, challenging solo gameplay (Easy and Hard difficulties).
> Hardware Calibration Overrides: Provides real-time 180° rotation software triggers via keyboard hotkeys (I for image inversion) to simplify physical overhead chassis mounting setups.
> Multisensory Feedback Loop: Delivers immediate auditory confirmation sound cues alongside particle-driven, physics-based fireworks visual celebrations for end-game states.
