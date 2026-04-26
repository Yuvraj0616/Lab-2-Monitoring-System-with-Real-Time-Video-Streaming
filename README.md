# Lab-2-Monitoring-System-with-Real-Time-Video-Streaming

## Overview
This lab demonstrates a simple real-time home monitoring system using Python, OpenCV, and Flask. The system captures live video from a webcam and streams it over the local network, allowing another device to view the video in a web browser.

## Project Structure
```
lab2/
├── app.py          # Main streaming application (runs on sender laptop)
└── README.md       # This file
```

## How It Works
The pipeline is: **Camera → Capture → Encode → Stream → Viewer**

- **Laptop A (Sender)**: Captures live video from webcam and broadcasts over the network
- **Laptop B (Viewer)**: Opens the stream in a web browser to watch in real-time

## Setup Instructions

### Prerequisites
- Python 3 installed on both laptops
- Webcam connected to sender laptop
- Both laptops on the same WiFi network

### Installation
On the sender laptop, install required packages:
```bash
pip install opencv-python flask
```

### Running the Stream (Sender - Laptop A)
1. Open Command Prompt in the project folder
2. Run the application:
   ```bash
   python app.py
   ```
3. Flask server will start on port 5000

### Finding the Sender IP Address
On Laptop A, open Command Prompt and run:
```bash
ipconfig
```
Find the IPv4 Address (e.g., `192.168.1.20`)

### Viewing the Stream (Viewer - Laptop B)
1. Open a web browser
2. In the address bar, type:
   ```
   http://SENDER_IP:5000
   ```
   Example: `http://192.168.1.20:5000`

## Lab Details

### Team Members
- Yuvraaj Singh (Sender)
- Partner (Viewer)

### Roles
- **Sender**: Yuvraaj Singh - Laptop running the streaming application
- **Viewer**: Partner - Laptop viewing the stream in browser

### Sender IP Address
172.20.10.4 (or 192.168.56.1)

### Testing Results
- [x] Webcam stream starts correctly
- [x] Viewer laptop can access the stream over WiFi
- [x] Video updates continuously in real-time
- [x] System behaves like a simple home monitoring camera

### Problems/Fixes
No major problems encountered. Flask server started successfully on port 5000.

## Expected Results

### On Sender Laptop (A)
- Webcam activates and captures video
- Flask server runs on port 5000
- Frames are captured and streamed continuously

### On Viewer Laptop (B)
- Browser connects to sender's IP address
- Live video is displayed
- Stream updates continuously in real-time

## Troubleshooting
If it does not work, check:
- Both laptops are on the same WiFi network
- Sender IP address is correct
- Windows Firewall allows Python through
- No other program is using the webcam
- Sender program is running before viewer opens the browser

## What This Lab Teaches
This lab demonstrates a simple real-time IoT video pipeline:
- Camera Node → Local Network → Web Stream → Viewer

This is similar to real systems such as:
- Home monitoring cameras
- Baby monitors
- Office observation systems
- Barn monitoring systems