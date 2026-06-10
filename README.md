# ImageProcessing_MRIImage
Padding, Fourier transform analysis, spatial filtering, and frequency-domain visualization using OpenCV, NumPy, and Matplotlib

An image processing exercise notebook focused on padding, Fourier transform analysis, spatial filtering, and frequency-domain visualization using OpenCV, NumPy, and Matplotlib.

## Overview

This notebook explores fundamental concepts in both the spatial and frequency domains. It includes exercises on:

- image padding strategies
- Fourier transform behavior
- noise reduction with median filtering
- magnitude spectrum visualization
- phase spectrum analysis

The notebook is structured as a practical assignment with multiple questions and visual comparisons.

## Features

- **Image Padding Analysis**  
  Compares different padding strategies and their impact on the Fourier transform.

- **Fourier Transform Computation**  
  Computes FFTs and visualizes transformed images.

- **Noise Reduction**  
  Uses median filtering to denoise a noisy hand image.

- **Magnitude Spectrum Visualization**  
  Displays frequency magnitude information.

- **Phase Spectrum Visualization**  
  Examines phase information in the frequency domain.

## Technologies Used

- Python
- OpenCV (`cv2`)
- NumPy
- Matplotlib

## Libraries Used
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
from google.colab.patches import cv2_imshow
