**Smart Driver Drowsiness Detection System using AI and Computer Vision**

 **Project Description**

This project implements a smart driver drowsiness detection system using AI, computer vision, and deep learning techniques. The system continuously monitors a driver’s facial features through a camera and detects early signs of fatigue such as prolonged eye closure, frequent blinking, and yawning.

It provides real-time audio/visual alerts to warn the driver and prevent accidents. The system is designed to be non-invasive, real-time, and scalable, making it suitable for integration into modern vehicle safety systems.

To scale beyond a basic prototype, the project also explores future integration with Advanced Driver Assistance Systems (ADAS) and sensor fusion techniques.

 **Problem Statement**

Driver drowsiness is one of the leading causes of road accidents, especially during:

Long-distance driving

Night-time travel

Monotonous highway conditions

Existing systems:

Depend on manual awareness

Do not continuously monitor driver state

Fail to detect early fatigue patterns

Lack real-time automated alerts

This results in delayed reactions and increased accident risk.

 **Proposed Solution**

The proposed system uses:

A camera to capture the driver’s facial video in real time

Computer Vision techniques to detect eyes and mouth

A Convolutional Neural Network (CNN) to classify alert vs drowsy states

An alert mechanism to immediately warn the driver

By analyzing temporal facial patterns, the system can detect drowsiness early and respond instantly.

 **Features**

Real-time driver face monitoring

Eye blink and eye-closure detection

Yawning detection using mouth analysis

CNN-based drowsiness classification

Audio/visual alert generation

Non-invasive and camera-based approach

Suitable for real-time and embedded deployment

 **Technologies Used**

Python

OpenCV

Convolutional Neural Networks (CNN)

Machine Learning

Computer Vision

 **Dataset Used**

Dataset Name: Open–Closed Eyes Dataset

Source: Kaggle

Description:

3000+ labeled images

Eye states: Open / Closed

Realistic lighting and facial variations

Suitable for real-time video analysis

 **System Components**
Component	Function
Camera	Captures real-time video of driver
Processing Unit (PC / Edge Device)	Runs AI and vision algorithms
CNN Model	Classifies alert vs drowsy state
Alert System	Audio / visual warning

 **Block Diagram**
           [ Camera ]
               |
       [ Video Frame Capture ]
               |
     [ Face & Feature Detection ]
               |
        [ CNN Classification ]
               |
        [ Drowsiness Decision ]
               |
       [ Audio / Visual Alert ]

 **Results & Performance**

Accuracy: 90–95% under clear visibility

Response Time: Real-time alert within seconds

Performance: Best in daylight and moderate-light conditions

Limitation: Reduced accuracy with occlusions (glasses, masks)

 **Future Scope**

Integration with ADAS systems

Sensor fusion (camera + steering behavior + heart rate)

Mobile app alerts and cloud monitoring

Personalized driver fatigue models

Deployment on embedded platforms (Raspberry Pi, Jetson Nano)

Use in industrial safety and aviation monitoring

 **Conclusion**

This project demonstrates an AI-based real-time driver drowsiness detection system that effectively identifies fatigue using facial behavior analysis. With high accuracy and low latency, the system provides a strong foundation for road safety enhancement and intelligent vehicle systems.
