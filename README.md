# 🌿 Enhancement of Tool for Enumerating Trees via Cartosat-2 Satellite Imagery (Continuation of ISRO-NRSC)

> Automated detection and counting of trees in high-resolution satellite imagery using CLAHE image enhancement, Multi-Otsu thresholding, and active contour detection — achieving <2% deviation from ground truth.

---

## 🌐 Complete info in this URL

👉 **[Research Findings Webpage](https://enumeration.netlify.app/)**

---

## 📡 Overview

*This is a government-affiliated academic research project. The original source code is not publicly available. This repository hosts the research portfolio and findings.*

This project builds a computer-aided tool to **detect and enumerate trees** from high-resolution panchromatic satellite imagery captured by **Cartosat-2** (Liss-IV sensor, 1m spatial resolution). The dataset covers Panchkula District, Haryana, India — provided by the **Haryana State Forest Department**.

The tool processes raw 32-bit TIFF satellite imagery through a multi-stage image processing pipeline and outputs geoferenced shape files compatible with **QGIS** for downstream geospatial analysis and forest management.

---

## ✨ Key Results

| Metric | Value |
|--------|-------|
| Detection deviation from ground truth | **< 2%** |
| Processing time per 22.5 km tile | **1.2 seconds** |
| Source image spatial resolution | **1 metre** |
| Raw dataset size | **~800 MB (32-bit TIFF)** |
| Test Case 1 — Trees detected | **806** |
| Test Case 2 — Trees detected | **3,733** |
| Test Case 3 — Trees detected | **3,289** |

---

## 🔬 Methodology

The system follows a 6-stage pipeline:

```
Cartosat-2 32-bit Image
        ↓
  Image Dicing (ERDAS IMAGINE)
  32-bit → 8-bit tiles
        ↓
  Image Enhancement
  CLAHE + Unsharp Masking
        ↓
  Image Segmentation
  Multi-Otsu Thresholding
        ↓
  Tree Detection
  Active Contour (findContours)
        ↓
  QGIS Export
  Georeferenced Shape Files
```

### Algorithms

**CLAHE (Contrast Limited Adaptive Histogram Equalization)**
Outperformed all other enhancement methods (Gaussian, Median, Wiener, Laplacian, Linear Contrast). Applied with `clipLimit=5`, it improves local contrast without amplifying noise in flat terrain regions.

**Unsharp Masking**
Applied in conjunction with CLAHE to sharpen tree crown edges and suppress background noise — significantly improving downstream contour detection quality.

**Multi-Otsu Thresholding**
Separates pixels into 3 intensity classes. Two threshold values cleanly isolate tree canopy from roads, buildings, and bare earth. Outperformed Binary, Truncated, and Thresh-to-Zero variants.

**Active Contour Detection**
OpenCV `findContours()` detects tree boundaries as continuous curves arranged hierarchically — enabling isolation of outer crown boundaries and precise polygon generation for each tree.

---

## 🗺️ QGIS — Geospatial Pipeline

QGIS is the central geospatial tool, bridging raw detection results to real-world geographic outputs:

1. Generate KML file (`.kml`) from satellite boundary shape file (`.shp`)
2. Clip region of interest from the full Haryana dataset using QGIS boundary masking
3. Export detected tree contours as georeferenced shape files per tile
4. Reassemble tiled shape files into a unified district-level tree map
5. Overlay results in Google Earth via KML for ground truth verification
6. Enable downstream use in vegetation management, forestry & urban planning

---

## 🛠️ Tools & Technologies

| Tool | Role |
|------|------|
| **QGIS** | Geospatial visualisation, shape file pipeline, KML generation |
| **ERDAS IMAGINE** | Image dicing, 32-bit → 8-bit conversion |
| **Python** | Core processing language |
| **OpenCV** | Image enhancement, contour detection |
| **NumPy** | Array computation |
| **Keras** | Deep learning support |
| **Google Earth** | Ground truth verification |
| **Tkinter** | GUI interface |
| **Visual Studio** | Development IDE |

---

## 📊 Applications

- 🌲 **Vegetation & Forest Management** — detect illegal deforestation and monitor tree cover change
- 🏙️ **Urban Planning** — green cover inventory in cities and municipalities
- 🌾 **Agriculture** — area-based plantation estimation
- 📍 **Forestry Development** — single-tree database construction for precision forestry
- 📐 **Area-based Estimations** — regional ecological biodiversity assessments

---

## 📁 Repository Structure

```
├── index.html          # Project showcase website (self-contained)
└── README.md           # This file
```

> **Note:** This is a government-affiliated research project. Raw satellite data is proprietary to the Haryana State Forest Department and is not included in this repository. The project showcase website (`index.html`) is a self-contained HTML file with all images embedded.

---



## 📄 Reference

> Koneru, Suvarna Vani, et al. *"Detection and Enumeration of Trees using Cartosat-2 High Resolution Satellite Imagery."* 2018 IEEE International Conference on Aerospace Electronics and Remote Sensing Technology (ICARES). IEEE, 2018.

---

## 👤 Author

**Vivek Kommareddy**  
Under the guidance of **Dr. K. Suvarna Vani**, Professor & Scientist
