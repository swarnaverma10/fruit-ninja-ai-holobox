🍉 Fruit Ninja AI — Holobox Edition
AI Gesture Controlled Browser Game using MediaPipe + Three.js

Live Demo

🌐 https://fruit-ninja-main-fo74w86za-swarnaverma10s-projects.vercel.app

GitHub Repo Link :

🌐 https://github.com/swarnaverma10/fruit-ninja-ai-holobox.git


Overview

Fruit Ninja AI – Holobox Edition is a browser-based gesture-controlled game where players slice flying fruits using only their hand movements.

Unlike traditional games, this project does not require a mouse, keyboard, or controller.

The application uses Google's MediaPipe Hands model to detect the user's hand in real time through the webcam. The index finger acts as the virtual blade, allowing users to slice fruits naturally in the air.

The game is designed as an interactive exhibition experience suitable for AI showcases, Holobox installations, museums, innovation centers, and technology demonstrations.

Features

✅ AI Hand Gesture Recognition

Real-time hand tracking
Finger tip detection
No controller required

✅ Gesture Based Gameplay

Slice fruits with your hand
Motion-based collision detection
Dynamic blade trail effect

✅ 3D Game Engine

Built using Three.js

Includes

3D fruits
Lighting
Camera
Particle explosion effects
Smooth rendering

✅ Modern UI

White premium exhibition theme
Floating webcam preview
Responsive layout
Minimal interface
Game HUD

✅ Gameplay

Score counter
Lives system
Increasing difficulty
Restart functionality
Tech Stack
Frontend
HTML5
CSS3
JavaScript (ES6)
AI
Google MediaPipe Hands
Graphics
Three.js
Browser APIs
WebRTC Camera
Canvas API
requestAnimationFrame
Deployment
Vercel
Project Structure
Fruit-Ninja-AI/

│
├── index.html
├── styles.css
├── game.js
├── README.md
│
└── assets/
How It Works
User opens the application.
Camera permission is requested.
MediaPipe detects the user's hand.
Index finger tip is tracked.
Finger movement creates a virtual blade.
Fruits spawn using Three.js.
Collision detection checks slicing.
Score increases after every successful slice.
Missing fruits reduces lives.
Game ends when lives reach zero.
AI Pipeline
Webcam
      │
      ▼
MediaPipe Hands
      │
      ▼
Finger Landmark Detection
      │
      ▼
Gesture Tracking
      │
      ▼
Collision Detection
      │
      ▼
Fruit Slice
      │
      ▼
Particle Explosion
      │
      ▼
Score Update
Libraries Used
Three.js
MediaPipe Hands
Camera Utils
Installation

Clone the repository

git clone https://github.com/USERNAME/fruit-ninja-ai.git

Go inside the folder

cd fruit-ninja-ai

Open using VS Code

code .

Run using Live Server

or

python -m http.server

Visit

http://localhost:8000
Controls
Action	Gesture
Slice Fruit	Move Index Finger
Start Game	Click Begin
Restart	Click Play Again
Browser Requirements
Chrome (Recommended)
Edge
Brave

Camera permission must be enabled.

Performance
Optimized renderer
Adaptive pixel ratio
Mobile support
Responsive layout
Lightweight implementation
Future Improvements
Multiple hand support
Sound effects
Fruit baskets
Egg objects
Power-ups
Leaderboard
Multiplayer
Difficulty levels
AR mode
Fullscreen kiosk mode
Deployment

Live Project

https://fruit-ninja-main-fo74w86za-swarnaverma10s-projects.vercel.app

Author

Swarna Verma

B.Tech CSE (AI & ML)

License

This project is developed for educational and exhibition purposes.