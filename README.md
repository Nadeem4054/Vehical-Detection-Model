# Vehicle Detection and Bridge Load Control on AWS EC2

A machine learning project deployed on an AWS EC2 Linux (Ubuntu) server. A pre-trained YOLOv8s model detects cars, buses and trucks in a video, tracks them, and estimates the load on a bridge (limit: 20 tons). The processed video is viewed in a web browser on port 8000.

## How it works

1. OpenCV reads the video frame by frame.
2. YOLOv8s detects vehicles and a tracker gives each one an ID.
3. Vehicles crossing the entry line add weight; crossing the exit line removes it.
4. Estimated weights: car 1.5 t, bus 12 t, truck 15 t.
5. The output shows the current load and whether the bridge is OPEN or CLOSED.

## Tech stack

Python, YOLOv8 (Ultralytics), OpenCV, pandas, cvzone, FFmpeg, AWS EC2

## EC2 setup

| Setting | Value |
|---|---|
| OS | Ubuntu Server 24.04 LTS |
| Instance type | t3.medium |
| Storage | 20 GB |
| Inbound port 22 | SSH |
| Inbound port 8000 | View result in browser |

## Deployment steps

Connect to the server:

```bash
ssh -i ml-key.pem ubuntu@<PUBLIC-IP>
```

Install system packages and clone the repository:

```bash
sudo apt update && sudo apt install -y git python3-venv libgl1 libglib2.0-0 ffmpeg
git clone https://github.com/Nadeem4054/Vehical-Detection-Model.git
cd Vehical-Detection-Model/yolov8-multiple-vehicle-detection
```

Create a virtual environment and install libraries:

```bash
python3 -m venv venv && source venv/bin/activate
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install ultralytics opencv-python pandas cvzone
```

Run the model and serve the result:

```bash
python mainh.py
mkdir -p web
ffmpeg -y -i output.mp4 -c:v libx264 -pix_fmt yuv420p web/result.mp4
python3 -m http.server 8000 --directory web
```

Open `http://<PUBLIC-IP>:8000/result.mp4` in a browser.

## Changes for EC2

The server has no display, so the script saves the output to `output.mp4` instead of opening a window.

## Limitations

- It processes a recorded video, not a live feed.
- Vehicle weights are estimates, and the simple tracker can sometimes change IDs.

## Output

![Vehicle detection output](Screenshot From 2026-12-21 19-46-07.png)




