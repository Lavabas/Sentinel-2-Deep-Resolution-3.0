# S2DR3 Super-Resolution for Sentinel-2 Imagery in Colombo, Sri Lanka
## Overview
This project demonstrates the use of the S2DR3 (Sentinel-2 Deep Resolution 3.0) module for generating super-resolved (1m/px) multispectral imagery from Sentinel-2 L2A data over Colombo, Sri Lanka. The model upscales all 12 Sentinel-2 bands originally available at 10m, 20m, and 60m resolution to a consistent 1m/px resolution.

<img width="1189" height="597" alt="image" src="https://github.com/user-attachments/assets/27fcefe4-2ecf-4400-968e-e586f63ab66b" />


## Note
  1. You can evaluate the quality of the super-resolved outputs using:
    - Spatial Accuracy (requires high-res ground truth)
    - Metrics: RMSE, PSNR, SSIM

  2. Spectral Fidelity (R² Score between upscaled and original S2)
    - Recommended if you're interested in preserving spectral integrity for analyses like NDVI, soil reflectance, etc.
  
## Credits
- Author of S2DR3: Yosef Akhtman
- Module Provider: Gamma Earth
- Maintainer of the model and wheel package: Gamma Earth

## Citation
- If you use this module in your work, please cite the original author: Yosef Akhtman, S2DR3: Effective 12-Band 10x Single Image Super-Resolution for Sentinel-2, October 2, 2023. https://medium.com/@yakhtman/s2dr3
