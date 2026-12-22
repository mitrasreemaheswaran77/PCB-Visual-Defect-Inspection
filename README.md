 **"PCB VISUAL DEFECT INSPECTOR"**.

## 1. Project Overview
Explain the PCB Visual Defect Inspector, a low-cost automated system designed to detect visible defects in Printed Circuit Boards (PCBs) and automatically sort them into PASS and REJECT categories.

## 2. Problem Statement
Explain the difficulties of manual PCB inspection, including time consumption, human errors, fatigue, and inconsistent defect detection.

## 3. Objectives
- Capture PCB images using an ESP32-CAM.
- Compare captured images with a defect-free reference image.
- Detect missing components, solder bridges, solder blobs, and other visible defects.
- Indicate inspection results using LEDs and a buzzer.
- Automatically sort PCBs using a servo motor.

## 4. Technologies Used
- Python 3
- OpenCV
- NumPy
- ESP32-CAM
- Arduino IDE
- Wi-Fi Communication
- HTTP Protocol
- ESP32Servo Library

## 5. Hardware Components
- ESP32-CAM (AI Thinker)
- ESP32-CAM MB Adapter
- Green LED
- Red LED
- 220-ohm resistors
- Active buzzer
- SG90 Servo Motor
- 5V Power Supply
- Breadboard
- Jumper Wires
- White LED Strips
- Cardboard Enclosure and Trays

## 6. System Architecture
Explain the three main sections:
1. Image Acquisition – ESP32-CAM captures the PCB image.
2. Image Processing – Python and OpenCV compare the captured image with the reference image.
3. Output and Sorting – LEDs, buzzer, and servo motor indicate and sort the PCB.

## 7. Working Principle
Explain the complete workflow:
1. Capture the PCB image using ESP32-CAM.
2. Send the image to the laptop through Wi-Fi.
3. Align the captured image with the reference image using ORB and RANSAC.
4. Convert images into grayscale and apply Gaussian Blur.
5. Calculate the absolute image difference.
6. Apply thresholding and morphological operations.
7. Detect defect regions using contours.
8. Generate the PASS or REJECT decision.
9. Activate the corresponding LED, buzzer, and servo motor.

## 8. Detection and Output
- PASS: Green LED ON, Red LED OFF, Buzzer OFF, Servo moves to 45 degrees.
- REJECT: Green LED OFF, Red LED ON, Buzzer ON, Servo moves to 135 degrees.
- IDLE: All indicators OFF, Servo at 90 degrees.

## 9. Software Requirements
Mention Python 3, OpenCV, NumPy, Requests, Arduino IDE, and ESP32 board package.

## 10. Project Structure
Provide a suitable GitHub folder structure containing:
- README.md
- pcb_inspect.py
- firmware.ino
- reference.jpg
- requirements.txt
- images/
- docs/

## 11. Installation and Setup
Provide step-by-step instructions to install the required Python libraries, configure the ESP32-CAM, connect it to Wi-Fi, capture the reference PCB image, and run the inspection program.

## 12. Results
Explain the software simulation results:
- Defect-free PCB: PASS.
- PCB with missing component and solder blob: REJECT.
Mention that the simulation was tested using synthetic PCB images and does not represent real-board accuracy measurements.

## 13. Advantages
- Low-cost inspection system.
- Reduces manual inspection effort.
- Provides quick visual and audible alerts.
- Automatically separates defective and defect-free boards.
- Requires only one reference image for each PCB design.

## 14. Limitations
- Sensitive to lighting and camera positioning.
- Cannot identify the exact defect category.
- Very small defects may not be detected.

## 15. Future Enhancements
- Deep learning-based defect classification.
- Conveyor belt integration.
- Higher-resolution camera.
- Web dashboard for inspection results.
- Raspberry Pi-based processing.

## 16. Team Members
Include the following project members:

1. Sasuthy A – 26EC282
2. Sowmithra M – 26EC319
3. Samiksha R – 26IT137
4. Mitra Sree M K – 26CS219
5. Dhanu B – 26CE012

## 17. Institution
KPR Institute of Engineering and Technology (Autonomous), Arasur, Coimbatore.

## 18. Conclusion
Provide a short conclusion highlighting how the project combines computer vision and embedded systems to create an affordable PCB inspection and sorting solution.

