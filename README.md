# Image_Processing_Based_Smart_Conveyor_Belt
An intelligent, real-time product detection and sorting system using computer vision and deep learning. This project was developed as a Final Year Project (FYP), integrating YOLOv8, Python, and Arduino Uno to automate the sorting process on a physical conveyor belt.

🚀 Project Overview
This project combines image processing, transfer learning, and embedded systems to create a smart conveyor belt that can detect and sort products in real-time using a camera and a mechanical system.
The system identifies products based on a trained YOLOv8 model, classifies them into six predefined categories, and controls actuators via an Arduino Uno to sort them accordingly on the conveyor belt.

🎯 Key Features
🔍 Real-time object detection using YOLOv8
🧠 Custom-trained model using transfer learning
🛠️ Hardware integration with Arduino Uno
🖥️ Python-based system to run inference and send commands
📦 Physical sorting mechanism on a conveyor belt
🧠 Classes Detected

The model is trained to detect and classify the following six product categories:
1.Facewash
2.Capri-soap
3.Lifebuoy-shampoo
4.Lifebuoy-soap
5.Surf
6.Lux

🛠️ Technologies Used
Technology	Description
1.Python	For image processing, inference, and control
2.YOLOv8	Deep learning model for real-time detection
3.OpenCV	Frame capturing and image manipulation
4.Arduino Uno	Microcontroller to control actuators
5.Serial Comm	Communication between Python & Arduino
