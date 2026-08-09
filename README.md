# 🛰️ Satellite Image Processing — Cropping, Compression, Contrast & Denoising




## 📋 Table of Contents

- [Overview](#-overview)
- [Source Image](#-source-image)
- [Pipeline Steps](#-pipeline-steps)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [Key Results](#-key-results)
- [Authors](#-authors)

---

## 🎯 Overview

This lab explores fundamental digital image processing operations applied to a real satellite image: geometric cropping, compression under multiple formats, contrast enhancement, and noise reduction. Each step is quantitatively evaluated using the **Mean Squared Error (MSE)** relative to the reference image.

---

## 🌍 Source Image

- **Source**: [ESA — Earth from Space](https://www.esa.int/esearch?q=earth+from+space&start=31)
- **Title**: *Earth from Space: Vienna's Danube divide*
- **Resolution**: Full resolution

---

## 🔄 Pipeline Steps

### 1️⃣ Geometric Operation — Cropping
A `cutimage()` function that crops a rectangular region of the image from a given starting pixel and dimensions, saved as `.png`. The cropped region is visualized overlaid on the original image (red rectangle).

### 2️⃣ Multi-format Compression
The cropped image is saved in 5 formats: **PNG, BMP, TIFF, GIF, JPEG**.
- File size comparison (bytes)
- **MSE** computed between each compressed format and the reference image to quantify information loss

### 3️⃣ Contrast Enhancement — Histogram Equalization
- Naïve per-channel (R, G, B) histogram equalization
- Explanation of this approach's limitation (color distortion)
- Correct implementation via the **YUV** color space (OpenCV): equalization applied only to the luminance channel **Y**, preserving color fidelity
- MSE-based evaluation between the original and equalized image

### 4️⃣ Noise Reduction — Spatial Filtering
"From scratch" implementation (no pre-built filtering function) of 4 filters applied channel-by-channel (R, G, B):

| Filter | Effect |
|---|---|
| **Mean (box)** | Smooths the image but blurs edges |
| **Gaussian** | Weighted smoothing, edges partially preserved |
| **Median** | Effectively removes salt-and-pepper noise while preserving edges |
| **Max** | Removes isolated dark pixels, can locally increase brightness |

Visual (side-by-side display) and quantitative (per-filter MSE) comparison to identify the best trade-off between denoising and detail preservation.

---

## 📁 Project Structure

```
.
├── TP2_ISAT_BENARBIA_AITHAMLAT.ipynb            # main notebook
├── Earth_from_Space_Vienna_s_Danube_divide.jpg  # ESA source image
├── cropped_png.png                              # cropped image (reference)
├── cropped_bmp.bmp
├── cropped_tiff.tiff
├── cropped_gif.gif
├── cropped_jpeg.jpeg
└── README.md
```

---

## ⚙️ Installation

**Requirements**
- Python ≥ 3.8

**Dependencies**

```bash
pip install pillow numpy matplotlib opencv-python
```

---

## 🚀 Usage

Open and run `TP2_ISAT_BENARBIA_AITHAMLAT.ipynb` cell by cell. The notebook follows this progression:

| Step | Content |
|---|---|
| 1 | Loading and displaying the satellite image |
| 2 | Geometric cropping of a region (200×200 px) |
| 3 | Saving and comparing 5 compression formats |
| 4 | MSE computation between compressed formats and the reference |
| 5 | Naïve (RGB) then correct (YUV) histogram equalization |
| 6 | Implementation of 4 denoising filters (mean, Gaussian, median, max) |
| 7 | Visual and MSE comparison of the filters |

---

## 📊 Key Results

- **Compression**: PNG offers the best fidelity (lowest MSE, lossless), at the cost of a larger file size than JPEG
- **Contrast**: equalization in the YUV space (Y channel only) preserves the original hues, unlike direct RGB equalization which distorts colors
- **Denoising**: the **median filter** offers the best trade-off between noise reduction and preservation of visual detail on this satellite image

---

