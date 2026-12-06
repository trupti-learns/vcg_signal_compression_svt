# VCG Signal Compression & Reconstruction Using Singular Value Thresholding (SVT)

> **Note:** Manuscript currently under review — all rights reserved. Please do not reuse or redistribute without permission.

Vectorcardiogram (VCG) signal compression and reconstruction pipeline built in Python using **Peak-Centered Period Normalization**, **SVD-based rank estimation**, and **iterative Singular Value Thresholding (SVT)** matrix completion.

## Overview

Multi-lead cardiac recordings require high sampling rates, creating storage and transmission overhead for remote monitoring. This project exploits the quasi-periodic structure of 3-lead VCG signals (`Vx`, `Vy`, `Vz`) to achieve high compression ratios while preserving clinical waveform fidelity.

## Dataset

- **Source**: [PhysioNet PTB Diagnostic ECG Database (`ptbdb`)](https://physionet.org/content/ptbdb/1.0.0/) accessed via `wfdb`
- **Signals Used**: 10 multi-lead patient records (channels 12, 13, 14 corresponding to Frank leads `Vx`, `Vy`, `Vz` sampled at 1000 Hz)

## Methodology

1. **Preprocessing & R-Peak Detection**: Applied a 5–18 Hz Butterworth bandpass filter (`scipy.signal.butter`, `filtfilt`), followed by differentiation, squaring, moving window integration, and `find_peaks` to locate PQRST/R-peak complexes.
2. **Beat Segmentation & Period Normalization**: Performed synthetic beat extension and Peak-Centered Period Normalization using Cubic Spline interpolation (`scipy.interpolate.CubicSpline`) to align variable-length cardiac cycles into a uniform 2D matrix.
3. **Rank Estimation**: Estimated optimal matrix rank via Singular Value Decomposition (SVD) using a 94% cumulative energy threshold.
4. **SVT Matrix Completion**: Reconstructed compressed signal matrices iteratively across `max_iter` values from 100 to 700.

## Results

| Metric | `max_iter = 500` | `max_iter = 700` |
| :--- | :---: | :---: |
| **Compression Ratio (CR)** | 40.09 | 40.09 |
| **Percent Root-Mean-Square Difference (PRD)** | 3.22% | 3.13% |
| **Quality Score (QS)** | 14.99 | 15.34 |
| **Signal-to-Noise Ratio (SNR)** | 30.29 dB | 30.51 dB |
| **Peak SNR (PSNR)** | 44.42 dB | 44.64 dB |
| **Waveform Similarity** | 99.85% | 99.86% |
| **Mean Squared Error (MSE)** | 0.000070 | — |

### Reconstructed Waveforms

![result_X_Comp_reconstructed.png](result_X_Comp_reconstructed.png)
![result_Y_comp_reconsturcted.png](result_Y_comp_reconsturcted.png)
![result_Z_comp_reconstructed.png](result_Z_comp_reconstructed.png)

## Tech Stack

- **Language**: Python
- **Signal Processing & Math**: NumPy, SciPy (`butter`, `filtfilt`, `find_peaks`, `CubicSpline`)
- **Biomedical Data**: WFDB (`wfdb`)
- **Data & Visualization**: Pandas, Matplotlib

## Setup & Usage

1. Clone the repository:
   ```bash
   git clone [https://github.com/truptie/vcg_signal_compression_svt.git](https://github.com/truptie/vcg_signal_compression_svt.git)
   cd vcg_signal_compression_svt
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open and run the notebook in Jupyter Notebook, VS Code, or Google Colab.
