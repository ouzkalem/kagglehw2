# xView3 SAR Vessel Detection — inzva DLSG#10 CV Week 2

## 🛰️ Overview

Multi-task deep learning solution for detecting and characterizing vessels in Satellite SAR (Synthetic Aperture Radar) imagery, as part of the inzva Deep Learning Study Group #10 Computer Vision challenge.

**Competition**: [inzva DLSG#10 CV Week 2](https://www.kaggle.com/competitions/inzva-dlsg-10-cv-week-2)

## 🎯 Tasks

| Task | Description | Metric |
|------|-------------|--------|
| Maritime Object Detection | Detect all vessels and infrastructure | F1 Score |
| Vessel Classification | Vessel vs. non-vessel (fixed infrastructure) | F1 Score |
| Fishing Classification | Fishing vs. non-fishing vessel | F1 Score |
| Vessel Length Estimation | Estimate vessel length in meters | Aggregate % Error |

## 🏗️ Architecture

- **Input**: 2-channel SAR (VH + VV polarizations) + ancillary features (wind, bathymetry, shore distance)
- **SAR Encoder**: 8-layer CNN with BatchNorm
- **Ancillary Encoder**: 2-layer MLP for scalar features
- **Fusion**: Concatenation + shared FC layers
- **Heads**: Detection, Vessel Classification, Fishing Classification, Length Regression

## 📋 Milestones

1. ✅ **Patch Detector** — 128×128 tile extraction & binary classification
2. ✅ **SAR Augmentation** — Rotation, flips, speckle noise (no ColorJitter)
3. ✅ **Multi-Modal Fusion** — SAR + ancillary data (wind/bathymetry/shoreline)
4. ✅ **Interpretability** — Captum Integrated Gradients visualization

## 🚀 Usage

1. Upload `inzva-dlsg-10-cv-week-2.zip` to Google Drive root
2. Open `xview3_vessel_detection.ipynb` in Google Colab
3. Set runtime to **GPU** (T4 recommended)
4. Run all cells

## 📁 Files

```
├── xview3_vessel_detection.ipynb   # Main Colab notebook
├── README.md                       # This file
└── .gitignore                      # Git ignore rules
```
