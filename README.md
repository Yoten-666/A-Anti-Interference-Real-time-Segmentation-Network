# A-Anti-Interference-Real-time-Segmentation-Network

This repository contains the official PyTorch implementation and the **MSD-SII** dataset for the paper:
> **An Edge-Based Online Mandrel Surface Defect Inspection System under Strong Industrial Interference**

## 🌟 Overview
This repository provides the code and dataset for automated mandrel surface defect inspection. 

Deployed on Jetson edge nodes, AIRSegNet achieves an inference speed of **371 FPS**, meeting real-time inspection demands, and attains a mean Intersection over Union (IoU) of **0.57**.

## 🏗️ Framework
The overall architecture of the proposed AIRSegNet is shown below:

![image](./Other/AIRSegNet.png)

## 🖼️ Mandrel Surface Defect Detection System
![Industrial Background](./Other/Background.png)

To address the aforementioned challenges, this study develops an automated detection and evaluation system for mandrel surface defects.

## 📷 360° Scanning Using an Annular Camera Array
![Annular Camera Acquisition](./Other/Imageacquisition.png)

This figure presents the design of the imaging and acquisition end for online detection. To ensure stable and high-quality acquisition results, the system adopts a uniform blue-light illumination subsystem, synchronized multi-camera line-scan imaging, and distributed cameras.

## 📊 MSD-SII Dataset & Preparation
We are releasing the **Mandrel Surface Defect under Strong Industrial Interference (MSD-SII)** benchmark, the first industrial mandrel defect dataset collected under strong interference conditions.
* **Complexity:** Includes severe defect-like interferences (e.g., water droplets, graphite contamination, oxide scale) to reflect real-world manufacturing challenges.

🔗 **Dataset Download Link:** 
https://drive.google.com/file/d/1sw-GylMHFMpZgD5hljdP5D-Z0qyqGyT0/view?usp=sharing (Google Drive)
https://pan.quark.cn/s/a1e43a37c396?pwd=y71b （夸克网盘）

### Directory Structure
After downloading the dataset, please organize it strictly according to the following structure:

```text
01Dataset/
├── images/
│   ├── train/
│   └── val/
└── labels/
    ├── train/
    └── val/
```

## ⚙️ Installation & Quick Start

**1. Clone the repository:**
```bash
git clone https://github.com/NEUMandrelInspection/A-Anti-Interference-Real-time-Segmentation-Network.git
cd A-Anti-Interference-Real-time-Segmentation-Network
```

**2. Install dependencies:**
```bash
pip install -r requirements.txt
```

**3. Data Preparation:**
Download the MSD-SII dataset and place it in the `01Dataset` directory.

**4. Execution (Training & Inference):**
This repository uses a unified script (`main.py`) for both training and inference. You can control the pipeline by modifying the configuration flags at the top of `main.py`.

* **To Train from scratch:**
    Open `main.py` and set:
    ```python
    epochs = 30                # Set to your desired number of epochs
    use_pretrained_model = 0   # 0: Train from scratch
    ```
    Then run:
    ```bash
    python main.py
    ```

* **To Run Inference / Prediction:**
    Open `main.py` and set:
    ```python
    epochs = 0                 # Skip training
    use_pretrained_model = 1   # Load the weights from default_best_model_path
    only_val_output = 1        # 1: Infer on validation set only, 0: Both train and val sets
    mask_output_only = 1       # 1: Output mask images only, 0: Output triplet images
    ```
    Then run:
    ```bash
    python main.py
    ```
    *Note: The predicted masks and evaluation metrics will be saved in the `02Output/` directory.*
