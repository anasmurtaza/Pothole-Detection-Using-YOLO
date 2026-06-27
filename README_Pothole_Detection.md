# 🛣️ Pothole Detection Using YOLOv5/YOLOv8

A computer vision project for detecting potholes on roads using YOLO object detection models. This repository includes notebook-based implementation for dataset preparation, model training, validation, and inference on images/videos.

---

## 📌 Project Overview

Potholes are a common road safety issue and can damage vehicles or cause accidents. This project uses YOLO-based object detection to automatically identify potholes from road images and videos.

The project contains two notebooks:

- `PotholeDetectionUsingYOLO5.ipynb`
- `yolov8_fine_tuning.ipynb`

The notebooks demonstrate model training, dataset downloading, visualization, validation, and prediction using the Ultralytics YOLO framework.

---

## ✨ Features

- Pothole detection using YOLO
- YOLOv5/YOLOv8 based workflow
- Dataset download and preparation
- Bounding box visualization
- Model training
- Model validation
- Image prediction
- Video prediction
- Result visualization

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook / Google Colab
- YOLOv5
- YOLOv8
- Ultralytics
- OpenCV
- Matplotlib
- Roboflow
- FastAPI
- FFmpeg

---

## 📂 Project Structure

```text
Pothole-Detection-Using-YOLO/
│
├── README.md
├── PotholeDetectionUsingYOLO5.ipynb
├── yolov8_fine_tuning.ipynb
├── requirements.txt
│
├── datasets/
│   └── pothole_dataset_v8/
│
├── runs/
│   └── detect/
│
└── results/
    ├── images/
    └── videos/
```

---

## 📊 Dataset

The dataset contains road images with pothole annotations in YOLO format.

YOLO annotation format:

```text
class_id x_center y_center width height
```

Class used:

```text
0: pothole
```

---

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Pothole-Detection-Using-YOLO.git
cd Pothole-Detection-Using-YOLO
```

### 2. Install Requirements

```bash
pip install -r requirements.txt
```

### 3. Open Notebook

```bash
jupyter notebook
```

Open any notebook:

```text
PotholeDetectionUsingYOLO5.ipynb
yolov8_fine_tuning.ipynb
```

---

## 📦 Required Libraries

```txt
ultralytics
opencv-python
matplotlib
roboflow
requests
fastapi
kaleido
python-multipart
uvicorn
```

---

## 🏋️ Model Training

Example YOLOv8 training command:

```bash
yolo task=detect mode=train model=yolov8n.pt imgsz=1280 data=pothole_v8.yaml epochs=5 batch=8
```

Example YOLOv8 medium training command:

```bash
yolo task=detect mode=train model=yolov8m.pt data=data.yaml epochs=70 imgsz=640
```

---

## ✅ Model Validation

```bash
yolo task=detect mode=val model=best.pt data=pothole_v8.yaml
```

---

## 🔍 Prediction

### Image Prediction

```bash
yolo task=detect mode=predict model=best.pt source=path/to/images
```

### Video Prediction

```bash
yolo task=detect mode=predict model=best.pt source=demo.mp4
```

---

## 📈 Results

The trained YOLO model can detect potholes in road images and videos by drawing bounding boxes around pothole regions.

Common output files include:

- `confusion_matrix.png`
- `results.png`
- `val_batch0_pred.jpg`
- Prediction images
- Prediction videos

---

## 🔮 Future Improvements

- Train on a larger pothole dataset
- Improve accuracy using more epochs
- Deploy model using Flask or FastAPI
- Build a Streamlit web app
- Add real-time camera detection
- Deploy on cloud platforms
- Add GPS-based pothole reporting

---

## 👨‍💻 Developer

**Muhammad Anas Murtaza**

GitHub: https://github.com/anasmurtaza

Linkedin: https://www.linkedin.com/in/m-anas-murtaza


Computer Vision | Machine Learning | Deep Learning

---

⭐ If you found this project helpful, please give it a star on GitHub.
