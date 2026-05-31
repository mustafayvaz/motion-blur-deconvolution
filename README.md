# Semi-Blind Deconvolution of Motion-Blurred License Plates

A computationally efficient, mathematically interpretable pipeline for
restoring motion-blurred vehicle license plates in Intelligent Transportation
Systems (ITS). Designed for real-time edge-computing forensic applications.

**Author:** Mustafa Ayvaz  
**Institution:** Abdullah Gül University, Department of Computer Engineering  
**Course:** COMP430 — Digital Image Processing, 2026

---

## Overview

This pipeline restores license plate legibility from motion-blurred
surveillance images without deep learning. It autonomously estimates the
blur kernel (PSF) and applies adaptive Wiener deconvolution.

### Pipeline Stages

```
Blurred Input
     │
     ▼
Band-Pass Filter + CLAHE          ← Frequency isolation & contrast enhancement
     │
     ▼
Cepstrum + Radon Transform        ← Autonomous PSF estimation (blur L and θ)
     │
     ▼
Wavelet MAD → K_adaptive(x,y)    ← Spatially adaptive noise-to-signal ratio
     │
     ▼
Adaptive Wiener Filter            ← Regularized inverse filtering
     │
     ▼
TV Regularization + Bilateral     ← Ringing suppression
+ CLAHE + Unsharp Masking
     │
     ▼
Restored License Plate
```

---

## Requirements

```bash
pip install numpy opencv-python scipy scikit-image pywavelets matplotlib
```

| Package | Version |
|---|---|
| Python | ≥ 3.8 |
| NumPy | ≥ 1.21 |
| OpenCV | ≥ 4.5 |
| scikit-image | ≥ 0.19 |
| PyWavelets | ≥ 1.3 |
| SciPy | ≥ 1.7 |
| Matplotlib | ≥ 3.4 |

---

## Usage

```bash
python main_pipeline_pyns.py
```

The script will:
1. Load the input image
2. Apply synthetic motion blur (configurable L and θ)
3. Run the full restoration pipeline
4. Display and save PSNR / SSIM / MSE / BRISQUE metrics

### Key Parameters (inside the script)

| Parameter | Default | Description |
|---|---|---|
| `blur_length` L | 5 / 15 / 25 px | Motion blur kernel length |
| `blur_angle` θ | 0° / 45° / 135° | Motion blur direction |
| `noise_sigma` σ | 0.005 | Additive Gaussian noise level |
| `clahe_clip` | 2.0 | CLAHE clip limit |
| `tv_weight` | 0.05 | TV regularization strength |
| `usm_strength` | 1.2 | Unsharp masking weight |

---

## Results

| Scenario | Blurred PSNR | Proposed PSNR | SSIM |
|---|---|---|---|
| Best Case (L=5, θ=0°) | 28.51 dB | **32.65 dB** | **0.9659** |
| Moderate Case (L=15, θ=45°) | 17.59 dB | **21.69 dB** | **0.7431** |
| Worst Case (L=25, θ=135°) | 14.38 dB | **17.60 dB** | **0.6168** |

The proposed pipeline outperforms classical baselines (Unsharp Masking,
Richardson-Lucy) across all degradation levels and matches the theoretical
True PSF upper bound in the Worst-Case scenario.

---

## Citation

If you use this code, please cite:

```
M. Ayvaz, "Semi-Blind Deconvolution of Motion-Blurred License Plates
Using Cepstrum-Based Parameter Estimation and Wiener Filtering,"
Abdullah Gül University, COMP430, 2026.
GitHub: https://github.com/mustafayvaz/motion-blur-deconvolution
```

---

## License

This project is submitted as academic coursework. All rights reserved by the author.
