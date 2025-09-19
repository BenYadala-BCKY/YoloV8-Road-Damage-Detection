# 🛣️ Road Damage Detection using YOLOv8  

## 📌 Overview  
This project implements a **deep learning-based road damage detection system** using the **YOLOv8** object detection model.  
The goal is to detect and classify different types of road damages such as cracks and potholes, enabling **smart city infrastructure monitoring** and automated maintenance planning.  

- **Dataset:** RDD2022 (47k+ road images across multiple countries)  
- **Framework:** Ultralytics YOLOv8  

---

## 🚀 Features  
- Preprocessing pipeline with data augmentations (rotation, scaling, brightness)  
- Fine-tuned **YOLOv8m/l** models with custom training  
- Evaluation metrics: **Precision, Recall, F1-score, mAP**  
- Ready for **real-time inference** deployment  

---

## 📂 Project Structure  
```text
├── Road_Damage_detection_yolo.ipynb   # Main Jupyter Notebook  
├── data/                              # Dataset (RDD2022)  
├── runs/                              # YOLOv8 training outputs  
├── requirements.txt                   # Dependencies  
└── README.md                          # Project description

Installation
1) Clone the repository: ```git clone https://github.com/BenYadala-BCKY/road-damage-detection-yolov8.git```
```cd road-damage-detection-yolov8```
2) Create environment and install dependencies: pip install -r requirements.txt
3) Download the RDD2022 dataset: Official source: [RDD2022 Dataset](https://data.mendeley.com/datasets/5ty2wb6gvg/3)

Train the Dataset:
yolo detect train data=data.yaml model=yolov8m.pt epochs=50 imgsz=640

Results:
YOLOv8m achieved ~60% accuracy (mAP).
Metrics: Precision, Recall, F1-score, mAP@0.5.

Future Work:
Improve accuracy with hyperparameter tuning.
Experiment with YOLOv8x and other detection models.
Deploy a real-time API using FastAPI/Flask + AWS Lambda.

License:
MIT License
