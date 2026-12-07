# Privacy-Preserving Face Blurring and Anonymization Tool

A Google Colab notebook that builds and evaluates a classical OpenCV pipeline for anonymizing faces in images and videos.

**Pipeline:** input → face detection → bounding-box expansion → anonymization → saved output → benchmark

## Features
- Face detection with the OpenCV Haar Cascade frontal-face detector
- Three anonymization methods: Gaussian blur, pixelation, solid fill
- Detection-parameter experiments and ground-truth evaluation (CelebA)
- Batch image anonymization with benchmarks
- Frame-by-frame video anonymization, HD performance benchmark, crowd-scene audit
- Robustness and failure-case analysis
- Command-line tool and configuration files

## Dataset
[CelebA on Kaggle](https://www.kaggle.com/datasets/zuozhaorui/celeba) (`zuozhaorui/celeba`), downloaded via KaggleHub.

## How to run
1. Open `Privacy_Preserving_Face_Blurring_Anonymization.ipynb` in Google Colab.
2. Run the setup cell to install dependencies.
3. Upload your own `kaggle.json` API key when prompted.
4. Run the remaining cells in order.

## Requirements
`kagglehub`, `opencv-python-headless`, `numpy`, `pandas`, `matplotlib`, `pillow`

## Limitations
This is a course prototype. It does not certify GDPR compliance or guarantee that every face is anonymized. Haar Cascade can miss profile, occluded, small, distant, or poorly lit faces.
