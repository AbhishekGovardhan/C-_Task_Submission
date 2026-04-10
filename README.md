# C++ Developer Technical Assignment

This repository contains solutions for the C++ Developer Technical Assignment.  
The project demonstrates knowledge of C++, multithreading, Qt framework, OpenCV, and GUI application development.

The assignment is divided into three tasks covering concurrency, real-time video capture, and image annotation.

---

# Task 1 – Multithreaded Even and Odd Number Printing

A console-based C++ application was developed to demonstrate multithreading and synchronization.

Two threads are created:
- One thread prints even numbers from 0 to 10
- One thread prints odd numbers from 1 to 9

The output is printed in alternating order using mutex and condition_variable to ensure proper synchronization between threads.

Technologies used:
- std::thread
- std::mutex
- std::condition_variable

Example output:
0 1 2 3 4 5 6 7 8 9 10

---

# Task 2 – Video Capture Application using Qt and OpenCV

A desktop GUI application was developed using Qt and OpenCV to capture live video from the webcam.

Features:
- Captures video from system camera
- Displays live video feed in GUI window
- Saves video recording to file
- Capture image snapshot using button click
- Application runs smoothly without freezing
- No error occurs when capture button is clicked before starting the camera

Technologies used:
- Qt Widgets
- OpenCV
- C++
- CMake
- Visual Studio 2022

Output files generated:
- output.avi (recorded video)
- img_0.png, img_1.png (captured images)

---

# Task 3 – Image Annotation Tool using Qt

A desktop-based Qt application was developed to load images and create polygon annotations.

Features implemented:
- Load image from local disk
- Display image in resizable window
- Maintain correct aspect ratio
- Zoom in functionality
- Zoom out functionality
- Polygon drawing using mouse clicks
- Each left mouse click adds polygon vertex
- Mouse movement shows preview polygon edge
- Double click closes polygon
- ESC key cancels current drawing
- Assign structure label to polygon
- Label displayed near annotation
- Annotation coordinates saved in JSON format

Example JSON structure:
[
  {
    "points": [
      [120,200],
      [150,250],
      [200,210]
    ]
  }
]

Technologies used:
- Qt Graphics View
- QGraphicsScene
- QPolygonF
- JSON storage
- Mouse events

---

# Tools and Technologies

Programming Language:
- C++

Frameworks:
- Qt 6.11 Widgets
- OpenCV 4.x

Build System:
- CMake

IDE:
- Qt Creator
- Visual Studio 2022

Concepts Covered:
- Multithreading
- Synchronization
- GUI development
- Event handling
- Real-time video processing
- Image annotation
- JSON data storage

---

# How to Run the Projects

Task 1:
Compile main.cpp using any C++ compiler supporting C++17.

Task 2:
Open project in Qt Creator.
Ensure OpenCV is installed.
Build and run the application.

Task 3:
Open project in Qt Creator.
Build and run the application.
Load image and start annotation.

---

# Project Structure

Task1_Multithreading
- main.cpp

Task2_Qt_OpenCV
- main.cpp
- mainwindow.cpp
- mainwindow.h
- mainwindow.ui
- CMakeLists.txt

Task3_ImageAnnotation
- main.cpp
- mainwindow.cpp
- mainwindow.h
- mainwindow.ui
- CMakeLists.txt

open cv:-https://sourceforge.net/projects/opencvlibrary/
make sure this file is present in the local disc:-C

README.md

---

# Author

C++ Developer Technical Assignment Submission
