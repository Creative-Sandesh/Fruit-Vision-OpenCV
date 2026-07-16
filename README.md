# FreshTrack Fruit Vision 🍎

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge">
</p>

<p align="center">
  <b>Computer vision workflow for fruit image analysis using OpenCV and Python.</b>
</p>

<p align="center">
  Image Processing • Segmentation • Morphology • Feature Detection
</p>

---

## 📌 Overview

FreshTrack Fruit Vision is an educational computer vision project developed for the Week 10 AI Fellowship assignment. It demonstrates practical image-processing techniques on fruit images, including segmentation, enhancement, feature extraction, and object detection.

### Key Objectives

- Perform fruit segmentation using color-based techniques
- Improve image quality with histogram and contrast methods
- Refine masks with morphological operations
- Detect edges, corners, and circular objects
- Extract fruit regions from mixed-fruit scenes
- Build an end-to-end image-processing pipeline

---

## ✨ What the Project Covers

### 🎨 Color Space & Segmentation

- RGB and HSV color-space transformations
- Color-based fruit masking
- Thresholding and brightness adjustment

### 📊 Histograms & Filtering

- Histogram analysis
- Histogram Equalization
- CLAHE enhancement
- Gaussian, median, and bilateral filtering

### 🔍 Morphological Processing

- Erosion and dilation
- Opening and closing
- Morphological gradient
- Mask cleanup and refinement

### 🎯 Shape & Feature Detection

- Canny edge detection
- Harris corner detection
- Hough circle detection
- Fruit ROI extraction

---

## 🛠 Tech Stack

| Technology | Purpose |
| --- | --- |
| Python | Core programming language |
| OpenCV | Image processing and computer vision |
| NumPy | Numerical computations |
| Matplotlib | Visualization |
| Pandas | Data handling |
| Jupyter Notebook | Interactive experimentation |

---

## 📂 Project Structure

```text
FreshTrack-Fruit-Vision/
├── imgAssignment.ipynb
├── imageProcessingLearning.ipynb
├── banana.jpg
├── green_apple.jpg
├── orange.jpg
├── strawberry.jpg
├── mixed_fruit_bowl.jpeg
├── fruit_pipeline_output.jpg
├── final_pipeline_output.jpg
└── README.md
```

---

## ⚙️ Installation

1. Create and activate a Python virtual environment using your preferred method.
2. Install the required packages:

```bash
pip install opencv-python numpy matplotlib pandas jupyter nbformat ipykernel
```

---

## 🚀 Running the Project

Launch Jupyter Notebook from the project folder:

```bash
jupyter notebook
```

Then open the notebook named imgAssignment.ipynb to explore the full workflow and generated outputs.

---

## 📸 Sample Outputs

The notebook produces visual results such as:

- Fruit segmentation masks
- Enhanced images
- Edge and feature detection results
- ROI extraction from mixed-fruit scenes

Example output files:

- fruit_pipeline_output.jpg
- final_pipeline_output.jpg

---

## 📚 Concepts Covered

This project demonstrates practical applications of:

- Digital image processing
- Color-space transformations
- Image enhancement techniques
- Histogram analysis
- Noise reduction methods
- Morphological operations
- Feature detection algorithms
- Object segmentation
- Computer vision pipelines

---

## 🔮 Possible Improvements

Future extensions could include:

- Deep learning-based fruit classification
- Real-time fruit detection with YOLO
- Fruit counting and tracking
- Fruit quality assessment and grading
- A simple web-based demo

---

## 📖 Educational Purpose

This repository is intended for learning and demonstration. It highlights core computer vision concepts and practical OpenCV workflows rather than serving as a production-ready fruit recognition system.

---

## ⭐ Support

If you found this project useful, consider giving it a star.

<p align="center">
  Built with Python and OpenCV
</p>
