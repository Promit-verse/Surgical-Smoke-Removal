# Laparoscopic Image Desmoking Using Dark-Channel Prior, Wiener and Histogram Methods

## Project Overview

This project investigates classical image-processing techniques for removing surgical smoke from laparoscopic images. It evaluates and compares different enhancement and restoration methods under varying image resolutions and bit-depth settings.

The primary objective is to analyze image quality, computational efficiency, and the effects of different modifications to the Dark Channel Prior (DCP) method.

## Dataset

This project uses **DesmokeData**, a paired laparoscopic image dataset introduced by Xia et al. (2024), as referenced in [10] of the assignment.

- **Dataset:** DesmokeData
- **Source:** [Official DesmokeData Repository](https://github.com/wxia43/DesmokeData)
- **Data type:** Paired laparoscopic images
- **Image pairs used:** 961
- **Original resolution:** 700 × 350 pixels
- **Image pairs:** Smoky input images and corresponding smoke-free reference images

The dataset is used to evaluate the performance of different smoke-removal and image-enhancement methods.

**Note:** The dataset is not included in this repository. Please refer to the official dataset repository for access and follow its download and usage instructions.

## Methods Implemented

The following methods were implemented and evaluated:

### 1. Baseline Methods
- No Operation (NoOp)
- Dark Channel Prior (DCP)
- Histogram Equalization (HE)
- Contrast Limited Adaptive Histogram Equalization (CLAHE)
- Wiener Deconvolution

### 2. Modified DCP Methods
- DCP with Scaled Patch Size (DCP_Scaled)
- DCP with HSV Value Channel Restoration (DCP_V)
- DCP with HSV Value Channel Restoration and Scaled Patch Size (DCP_V_Scaled)
- DCP with HSV Value Channel Restoration, Scaled Patch Size, and Denoising (DCP_V_Scaled_Den)

These modifications were explored to investigate the effects of patch-size adjustment, brightness-channel restoration, and denoising on image quality.

## Experimental Setup

The experiments were conducted using different image resolutions and bit-depth configurations.

### Image Resolutions

| Resolution | Image Dimensions |
|---|---|
| Original | 700 × 350 |
| Half | 350 × 175 |
| Quarter | 175 × 88 |

### Bit-Depth Configurations

- 8-bit per channel
- 6-bit per channel
- 4-bit per channel

The experiments evaluate how changes in image resolution and bit depth affect restoration quality and computational performance.

## Evaluation Metrics

The methods were evaluated using the following metrics:

- **PSNR (Peak Signal-to-Noise Ratio):** Measures pixel-level similarity between the processed image and its reference.
- **SSIM (Structural Similarity Index):** Measures structural similarity between the processed image and its reference.
- **CIEDE2000:** Measures perceptual colour difference. Lower values indicate less colour difference.
- **Edge F1 Score:** Evaluates similarity in edge structures.

Computational performance was also analyzed through processing time per image at different resolutions.

## Repository Structure
```
Surgical-Smoke-Removal/
│
├── README.md
├── Source Code.ipynb
├── requirements.txt
│
├── results/
│   └── Desmoke_Results.zip
│
└── figures/
    │
    ├── comparison/
    │   ├── baseline_vs_modified_metrics.png
    │   ├── bit_depth_psnr_comparison.png
    │   ├── dcp_patch_size_sweep.png
    │   ├── visual_comparison_501.png
    │   └── visual_comparison_214.png
    │
    ├── success_cases/
    │   └── success_cases.png
    │
    └── failure_cases/
        └── failure_cases.png
```
*The directory structure may be adjusted according to the files uploaded to the repository.*

## Installation and Requirements

### Prerequisites

- Python 3.12.12
- Jupyter Notebook or Google Colab

### Install Dependencies

Install the required Python libraries using:

```bash
pip install -r requirements.txt
```

The project uses libraries such as:

- NumPy
- Pandas
- OpenCV
- Matplotlib
- Scikit-image
- SciPy
- Pillow

## How to Run

1. Clone or download this repository:

```bash
git clone https://github.com/YOUR_USERNAME/Surgical-Smoke-Removal.git
```

2. Navigate to the project directory:

```bash
cd Surgical-Smoke-Removal
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Download the DesmokeData dataset from the official repository:

   https://github.com/wxia43/DesmokeData

5. Place the dataset in the appropriate directory and update the dataset path in the notebook if necessary.

6. Open the  Notebook:

```bash
 notebook Source Code.ipynb
```

7. Run the notebook cells sequentially to reproduce the experiments, generate evaluation metrics, and visualize the results.

## Reproducibility

The experiments were conducted using the following configuration:

- **Random Seed:** 42
- **Python Version:** 3.12.12
- **Execution Environment:** Google Colab 
- **Hardware:** Intel Xeon CPU @ 2.00GHz
- **CPU Cores:** 2
- **Processing Unit:** CPU (No GPU)

For reproducibility, use the same dataset, configuration parameters, and random seed as specified in the notebook.

## Results and Analysis

The project provides a comparative evaluation of classical image-processing methods and modified DCP-based approaches.

The analysis includes:

- Image-quality comparison across different methods.
- Effects of image resolution and bit-depth reduction.
- DCP patch-size sensitivity analysis.
- Evaluation of HSV Value-channel-based restoration.
- Effects of additional denoising.
- Computational efficiency and processing-time comparison.
- Visual analysis of successful and unsuccessful restoration cases.

The results demonstrate that the performance of a restoration method depends on image characteristics and experimental configurations. No single method performs best across every evaluation metric and test condition.

## Limitations

- The evaluation is based on paired image comparisons and may be affected by differences between the smoky input and its corresponding smoke-free reference.
- The project focuses on classical image-processing methods rather than deep-learning-based restoration.
- Temporal consistency and video flicker suppression are not implemented.
- The experiments do not establish clinical effectiveness or validate the methods in real surgical workflows.

## References

1. He et al. (2011). *Single Image Haze Removal Using Dark Channel Prior.*
2. Yang and Liu (2025). *Laparoscopic Image Desmoking Using U-Net with New Loss Function and Integrated Differentiable Wiener Filter.*
3. Wu et al. (2026). *DCP-TS: A Unified Spatiotemporal Framework for Real-Time Desmoking and Flicker Suppression in Laparoscopic Surgical Videos.*
4. Xia et al. (2024). DesmokeData dataset paper, as cited in reference [10] of the assignment.

For the complete bibliographic details, please refer to the original publications and the assignment reference list.

## Authors

**Group 3**

- Member 1: Promit Saha
- Member 2: Ayon Shyam
- Member 3: Prabak Chowdhury

**Subject:** Digital Image Processing Assignment  
**Topic:** Laparoscopic Image Desmoking Using Dark-Channel Prior, Wiener and Histogram Methods
