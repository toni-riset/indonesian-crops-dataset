# Indonesian Crops Image Dataset (Sorghum, Tobacco, Cabbage, and More)

![License](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)
![Dataset Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)
![Task](https://img.shields.io/badge/Task-Image%20Classification%20%7C%20Object%20Detection-green.svg)

## 📌 Overview
This repository provides a curated dataset of Indonesian agricultural crop images—including **sorghum** (*Sorghum bicolor*), **tobacco** (*Nicotiana tabacum*), **cabbage** (*Brassica oleracea*), and additional regional crops. The dataset is designed to support research in computer vision, precision agriculture, remote sensing, and machine learning.

---

## 📊 Dataset Summary & Statistics

| Class / Crop | Scientific Name | Total Images | Resolution | Capture Angle |
| :--- | :--- | :---: | :---: | :--- |
| **Sorghum** | *Sorghum bicolor* | `[e.g., 500]` | `[e.g., 4000 x 3000 px]` | `[e.g., Top-down / Oblique]` |
| **Tobacco** | *Nicotiana tabacum* | `[e.g., 500]` | `[e.g., 4000 x 3000 px]` | `[e.g., Top-down / Oblique]` |
| **Cabbage** | *Brassica oleracea* | `[e.g., 500]` | `[e.g., 4000 x 3000 px]` | `[e.g., Top-down / Oblique]` |
| **Total** | — | **`[e.g., 1,500]`** | — | — |

---

## 📸 Data Acquisition Details
* **Location:** West Java, Indonesia
* **Capture Device / Sensor:** UAV / Drone Camera DJI Mavic 3 Classic
* **Altitude / Distance:** 5–15 meters AGL
* **Lighting Conditions:** Natural daylight, morning to afternoon (08:00 – 12:00 WIB)
* **File Format:** .JPG
* **Color Space:** RGB]

---

## 📂 Directory Structure

```text
indonesian-crops-dataset/
├── raw/
│   ├── sorghum/
│   │   ├── sorghum_0001.jpg
│   │   └── ...
│   ├── tobacco/
│   │   ├── tobacco_0001.jpg
│   │   └── ...
│   └── cabbage/
│       ├── cabbage_0001.jpg
│       └── ...
├── annotations/          # Optional: YOLO (.txt), COCO (.json), or Pascal VOC (.xml)
├── scripts/              # Optional: Preprocessing, color selection, or data split scripts
├── LICENSE
└── README.md
