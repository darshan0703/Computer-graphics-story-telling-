Thirsty Crow — Computer Graphics Mini Project

Overview
Thirsty Crow is a Computer Graphics and Visualization mini-project that brings the classic moral story “The Thirsty Crow” to life through OpenGL animation.
The project demonstrates key computer graphics concepts such as object rendering, color filling, transformations, and basic animation sequencing, built entirely in C++ using GLUT.

Objectives
1.To graphically represent the well-known tale “The Thirsty Crow”.
2.To implement 2D graphics rendering and real-time animation using OpenGL.
3.To demonstrate user interaction through keyboard inputs.

Storyline
A thirsty crow finds a pot with little water left. Unable to reach it, the clever crow drops stones into the pot until the water level rises high enough for him to drink.
The project visually illustrates this sequence step-by-step.

Technologies Used
Language: C++
Graphics Library: OpenGL Utility Toolkit (GLUT)
Platform Compatibility: macOS / Linux / Windows

Features
1.Clean 2D visualization with dynamic color rendering.
2.Smooth transitions between story scenes.
3.Interactive controls for progressing through the story.
4.Portable — runs on any system supporting OpenGL/GLUT.

Controls
| Key | Action |
|-----|---------|
| SPACE | Start or continue the story |
| ESC | Exit the program |

Project Structure
Thirsty_Crow/
│
├── main.cpp              # Core source code
├── README.txt            # Project documentation
├── assets/               # (Optional) additional resources
└── screenshots/          # Screenshots of the project

Author
Darshan M
USN: 1EW19CS030
Guided by Dr. Dayananda R B

Installation & Run
For macOS / Linux:
g++ main.cpp -o thirsty_crow -framework OpenGL -framework GLUT
./thirsty_crow

For Windows:
g++ main.cpp -o thirsty_crow -lfreeglut -lopengl32 -lglu32
thirsty_crow.exe

Future Enhancements
1.Add background music and voice narration.
2.Introduce multiple short story modes.
3.Implement smoother crow and water animations.

Acknowledgment
This project was developed as part of the Computer Graphics and Visualization Laboratory (18CSL67) curriculum.
Special thanks to the faculty and peers for guidance and feedback.
