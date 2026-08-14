# 🌊 AquaVision-X

### A Multimodal CNN–XAI Framework for Marine Plastic Waste Detection Using Drone-Based Aerial Imagery

<p align="center">

**AI-Powered Marine Plastic Detection • Computer Vision • Deep Learning • Explainable AI**

</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Deep%20Learning-CNN-orange?style=for-the-badge" alt="Deep Learning">
  <img src="https://img.shields.io/badge/Computer%20Vision-OpenCV-green?style=for-the-badge&logo=opencv" alt="Computer Vision">
  <img src="https://img.shields.io/badge/Explainable%20AI-Grad--CAM-purple?style=for-the-badge" alt="Explainable AI">
  <img src="https://img.shields.io/badge/Domain-Marine%20Conservation-teal?style=for-the-badge" alt="Marine Conservation">

</p>

---

## 📌 About the Project

**AquaVision-X** is a multimodal deep learning framework designed to detect **marine plastic waste from drone-based aerial imagery**.

The project combines **Convolutional Neural Networks (CNNs)** with **Explainable Artificial Intelligence (XAI)** to provide both automated detection and visual explanations of model predictions.

The framework also incorporates **visual information with contextual/environmental metadata** to improve reliability across different environmental conditions such as water conditions, lighting environments, and shoreline locations.

The system provides a user-friendly interface for:

* 📤 Uploading aerial images
* 🤖 Automated marine plastic detection
* 📦 Visualizing detected regions using bounding boxes
* 🔥 Generating XAI heatmaps using Grad-CAM
* 📊 Understanding the regions influencing the model's prediction

---

## 🎯 Problem Statement

Marine plastic pollution is a major environmental challenge. Manually monitoring large coastal and marine areas is time-consuming, difficult to scale, and dependent on human observation.

AquaVision-X aims to address this challenge by using **drone-based aerial imagery and deep learning** to automatically identify marine plastic waste and provide interpretable visual explanations for the model's decisions.

---

## 🎯 Objectives

The project focuses on three major objectives:

### 1. CNN-Based Detection

Develop a CNN-based deep learning model capable of detecting marine plastic waste from aerial drone imagery.

### 2. Multimodal Framework

Combine visual image information with contextual/environmental metadata to improve detection reliability.

### 3. Explainable AI

Integrate XAI techniques such as **Grad-CAM** to make the detection process more transparent and interpretable.

---

## ✨ Key Features

* 🚁 **Drone-Based Aerial Image Analysis**
* 🧠 **CNN-Based Deep Learning**
* 🔀 **Multimodal Data Processing**
* 🌊 **Marine Plastic Waste Detection**
* 📦 **Bounding Box Visualization**
* 🔥 **Grad-CAM Explainability**
* 👁️ **Visual AI Interpretation**
* 🖥️ **User-Friendly Interface**
* ⚡ **Automated Detection Workflow**
* 🌱 **Marine Conservation Application**

---

## 🏗️ System Architecture

```text
                    ┌──────────────────────┐
                    │      Drone / UAV     │
                    │   Aerial Imagery     │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │ Image Preprocessing  │
                    └──────────┬───────────┘
                               │
                 ┌─────────────┴─────────────┐
                 │                           │
                 ▼                           ▼
       ┌──────────────────┐       ┌────────────────────┐
       │   Visual Data    │       │ Contextual Metadata│
       │   Drone Image    │       │ Environmental Data │
       └────────┬─────────┘       └──────────┬─────────┘
                │                            │
                └─────────────┬──────────────┘
                              ▼
                   ┌─────────────────────┐
                   │ Multimodal Feature │
                   │       Fusion        │
                   └──────────┬──────────┘
                              ▼
                   ┌─────────────────────┐
                   │     CNN Model       │
                   │ Feature Extraction  │
                   │    & Detection      │
                   └──────────┬──────────┘
                              ▼
                   ┌─────────────────────┐
                   │ Marine Plastic      │
                   │     Detection       │
                   └──────────┬──────────┘
                              │
                ┌─────────────┴─────────────┐
                ▼                           ▼
       ┌─────────────────┐        ┌─────────────────┐
       │ Bounding Boxes  │        │     Grad-CAM    │
       │   Detection     │        │  XAI Heatmap    │
       └────────┬────────┘        └────────┬────────┘
                │                          │
                └────────────┬─────────────┘
                             ▼
                  ┌─────────────────────┐
                  │    User Interface   │
                  │ Detection + XAI     │
                  │     Visualization   │
                  └─────────────────────┘
```

---

## 🔄 Project Workflow

```text
Drone Image
     ↓
Image Upload
     ↓
Preprocessing
     ↓
Visual Feature Extraction
     +
Contextual Metadata
     ↓
Multimodal Processing
     ↓
CNN-Based Detection
     ↓
Marine Plastic Identification
     ↓
Bounding Box Generation
     ↓
Grad-CAM Explanation
     ↓
XAI Heatmap
     ↓
Final Visualization
```

---

## 🧠 Technologies & Concepts

| Technology / Concept     | Purpose                                    |
| ------------------------ | ------------------------------------------ |
| **Python**               | Core programming language                  |
| **Deep Learning**        | Learning complex visual patterns           |
| **CNN**                  | Image feature extraction and detection     |
| **Computer Vision**      | Processing and analyzing aerial imagery    |
| **Multimodal Learning**  | Combining image and contextual information |
| **Explainable AI (XAI)** | Making model predictions interpretable     |
| **Grad-CAM**             | Generating visual explanation heatmaps     |
| **Drone/UAV Imagery**    | Capturing aerial environmental images      |

> **Note:** Add the exact libraries/frameworks used in your implementation (for example, TensorFlow, PyTorch, OpenCV, Streamlit, Flask, etc.) once they are confirmed from your actual source code.

---

## 🔥 Explainable AI with Grad-CAM

AquaVision-X uses **Explainable Artificial Intelligence (XAI)** to improve the interpretability of deep learning predictions.

### Why XAI?

Deep learning models can make accurate predictions, but understanding **why** a model produced a particular result can be difficult.

Grad-CAM helps visualize the image regions that contributed to a model's prediction.

### Concept

```text
Input Image
     ↓
CNN Model
     ↓
Prediction
     ↓
Grad-CAM
     ↓
Activation / Heatmap
     ↓
Highlighted Important Regions
```

The heatmap provides a visual explanation of the regions influencing the detection.

---

## 📥 Input

The primary input is:

* Drone-based aerial imagery

The multimodal framework additionally considers contextual/environmental information associated with the visual data.

---

## 📤 Output

The system provides:

* Marine plastic waste detection
* Bounding boxes around detected regions
* Grad-CAM/XAI heatmaps
* Visual interpretation of model predictions

---

## 🌊 Environmental Factors

The framework is designed to improve reliability across environmental conditions including:

* 💧 Water conditions
* ☀️ Lighting environment
* 🏖️ Shoreline location

---

## 🖥️ User Interface

The application provides an interface through which users can:

1. Upload an aerial image.
2. Process the image through the detection system.
3. View the detected marine plastic regions.
4. Visualize bounding boxes.
5. View XAI/Grad-CAM heatmaps.
6. Understand which image regions influenced the prediction.

---

## 📊 Project Outcomes

The project aims to provide:

* Accurate marine plastic detection using a trained CNN model.
* Interpretable Grad-CAM heatmaps.
* A user-friendly interface for image upload and visualization.
* A scalable and interpretable approach for marine conservation applications.

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/AquaVision-X.git
cd AquaVision-X
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
python app.py
```

> Replace the command above with the actual command used by your project.

---

## 📁 Recommended Repository Structure

```text
AquaVision-X/
│
├── 📁 dataset/
│   └── README.md
│
├── 📁 models/
│   └── trained_model/
│
├── 📁 src/
│   ├── preprocessing.py
│   ├── detection.py
│   ├── multimodal.py
│   └── gradcam.py
│
├── 📁 static/
│   └── screenshots/
│
├── 📁 templates/
│   └── index.html
│
├── 📄 app.py
├── 📄 requirements.txt
├── 📄 README.md
├── 📄 .gitignore
└── 📄 LICENSE
```

**Adjust this structure according to your actual project files. Do not create folders just for appearance if they aren't used by your implementation.**

---

## 📸 Screenshots

Add your project screenshots here after uploading them to GitHub.

### Home / Upload Page

```text
![AquaVision-X Interface](static/screenshots/home.png)
```

### Detection Result

```text
![Detection Result](static/screenshots/detection.png)
```

### Grad-CAM Explanation

```text
![Grad-CAM Heatmap](static/screenshots/gradcam.png)
```

---

## 📈 Results

AquaVision-X demonstrates the use of CNN-based deep learning for marine plastic detection from aerial drone imagery.

The system combines:

**Detection + Context + Explainability**

to create a more interpretable marine plastic monitoring framework.

> Add your actual evaluation metrics here when available, such as **Accuracy, Precision, Recall, F1-Score, mAP, IoU**, or other metrics used in your implementation.

---

## 🌱 Applications

Potential applications include:

* 🏖️ Coastal monitoring
* 🌊 Marine pollution monitoring
* ♻️ Plastic waste identification
* 🚁 Drone-based environmental surveys
* 🌱 Marine conservation
* 🧹 Coastal cleanup planning
* 📊 Environmental research

---

## 🔮 Future Scope

The submitted project identifies **underwater plastic detection using multispectral sensing** as a future direction.

Possible future development can include extending the framework toward underwater environments and additional sensing modalities.

---

## 📚 References

1. Azhan Mohammed, *ResAttUNet: Detecting Marine Debris using an Attention activated Residual UNet*, arXiv preprint, 2022.
2. M. Srinivasa Rao, *Hybrid Deep Learning Approach for Marine Debris Detection in Satellite Imagery Using UNet with ResNext50 Backbone*, JASTT, 2025.
3. Thi Linh Chi Tran, Zhi-Cheng Huang, Kuo-Hsin Tseng & Ping-Hsien Chou, *Detection of Bottle Marine Debris Using Unmanned Aerial Vehicles and Machine Learning Techniques*, Drones, 2022.
4. *Large-area automatic detection of shoreline stranded marine debris using deep learning*, International Journal of Applied Earth Observation and Geoinformation, 2023.
5. Bhanumathi M., Dhanya S., Gugan R., Kirthika K. G., *Marine Plastic Detection Using Deep Learning*, Advances in Parallel Computing, 2022.

---

# 👨‍💻 Team

### Bussi Sai

**B.Tech – Computer Science and Engineering**

🔗 **GitHub:** `YOUR_GITHUB_URL`
🔗 **LinkedIn:** `YOUR_LINKEDIN_URL`

### Pallegar Jagruthi

**B.Tech – Computer Science and Engineering**

🔗 **GitHub:** `TEAMMATE_GITHUB_URL`
🔗 **LinkedIn:** `TEAMMATE_LINKEDIN_URL`

### Mohammed Sohail

**B.Tech – Computer Science and Engineering**

🔗 **GitHub:** `TEAMMATE_GITHUB_URL`
🔗 **LinkedIn:** `TEAMMATE_LINKEDIN_URL`

---

## 👨‍🏫 Project Guide

**Mr. Tummala Vinay Goud**
Assistant Professor
Department of Computer Science and Engineering

**Area of Interest:** Data Science

---

## 🎓 Academic Information

**Department:** Computer Science and Engineering
**Program:** B.Tech
**Batch:** 2023–2027
**Academic Year:** 2025–2026
**Project Type:** Mini Project

---

## 📜 Disclaimer

This repository contains an academic project developed as part of the B.Tech Computer Science and Engineering curriculum.

---

## ⭐ Support

If you find this project interesting or useful, consider giving the repository a ⭐ on GitHub.

---

<p align="center">

### 🌊 AquaVision-X

**Using Artificial Intelligence for a cleaner marine environment.**

</p>
