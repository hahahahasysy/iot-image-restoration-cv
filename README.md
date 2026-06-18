# iot-image-restoration

**IoT Visual Perception & Image Restoration Toolkit** | 物联网视觉感知与图像复原工具箱

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg)](https://opencv.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Overview

IoT cameras (ESP32-CAM, Raspberry Pi Camera, etc.) commonly produce degraded images due to sensor noise, JPEG compression artifacts, motion blur, and low-light conditions. This toolkit provides classical computer vision algorithms to restore signal quality before feeding images to downstream models.

## Algorithms

| Category | Methods |
|----------|---------|
| **Noise simulation** | Gaussian, Salt & Pepper |
| **Denoising** | Mean, Box (3×3), Gaussian (3×3), Median (3×3), Bilateral |
| **Restoration** | Inverse filter, **Wiener filter** (frequency domain, MSE-minimizing) |
| **Enhancement** | Histogram equalization, CLAHE, gamma correction |
| **Transform** | Fourier analysis, frequency-domain filtering |
| **Compression** | Quality-aware JPEG, PNG re-compression |
| **Geometric** | Rotation, translation, scaling, flipping |

## Quick Start

```bash
pip install -r requirements.txt
python main.py --input data/original/your_image.png --mode denoise
```

Results are saved to `data/results/`.

## Project Structure

```
iot-image-restoration/
├── main.py          # CLI entry point
├── requirements.txt
├── src/
│   ├── filters.py       # Spatial-domain filters (mean / Gaussian / bilateral …)
│   ├── noise.py         # Noise simulation
│   ├── restoration.py   # Inverse filter + Wiener filter
│   ├── enhance.py       # Histogram EQ, CLAHE, gamma
│   ├── transform.py     # Fourier + geometric transforms
│   ├── compression.py   # JPEG / PNG compression helpers
│   └── io_utils.py      # Image I/O with Chinese-path support
└── data/
    └── original/        # Place input images here
```

## Requirements

```
numpy
opencv-python
Pillow
```

## Use Case Example

```python
from src.filters import bilateral_filter
from src.restoration import wiener_filter
import cv2

img = cv2.imread("data/original/noisy.png")
denoised = bilateral_filter(img, d=9, sigma_color=75, sigma_space=75)
restored = wiener_filter(denoised, kernel_size=5, noise_var=0.01)
cv2.imwrite("data/results/restored.png", restored)
```

## License

MIT © 2026 hahahahasysy

---

## 中文简介

针对 IoT 摄像头常见图像退化（传感器噪声、JPEG 压缩、运动模糊、低光）的经典图像复原工具箱。实现了维纳滤波（频域 MSE 最小化）、双边滤波、直方图均衡、几何变换等算法，可作为边缘视觉流水线的预处理模块。
