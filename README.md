# 🔭 Stereo Depth Estimation with Semi-Global Matching (SGM)

A computer vision notebook that implements and evaluates **Semi-Global Matching (SGM)** for depth map estimation from stereo image pairs. Includes ground truth comparison, quantitative error analysis, and hyperparameter optimization.

---

## Overview

Stereo depth estimation reconstructs 3D depth information from two 2D images taken from slightly different viewpoints — mimicking human binocular vision. This notebook implements OpenCV's SGBM (Semi-Global Block Matching) algorithm, compares its output against ground truth disparity maps, and analyzes estimation quality using standard error metrics.

---

## What's Inside

**1. Image Loading & Preprocessing**
Stereo image pairs are loaded in grayscale. Grayscale is used intentionally — depth estimation relies on brightness differences between pixels, not color, so discarding color channels reduces computation without losing information.

**2. SGM Disparity Estimation**
The core algorithm uses `cv2.StereoSGBM_create` with 3-way matching mode (`STEREO_SGBM_MODE_SGBM_3WAY`) for higher accuracy. Key parameters:
- `numDisparities`: search range for matching pixels across images
- `P1` / `P2`: penalty terms that control surface smoothness — small penalties for gradual depth changes, large penalties for sharp discontinuities
- `blockSize`: neighborhood size for matching cost computation

**3. Ground Truth Loading**
Ground truth disparity maps are loaded from `.pfm` format (Portable Float Map), a standard format in stereo benchmarks. Infinity and NaN values are handled explicitly before comparison.

**4. Error Analysis**
Quantitative evaluation of SGM against ground truth:
- **MAE** (Mean Absolute Error) — average pixel-level disparity error
- **RMSE** (Root Mean Square Error) — penalizes large errors more heavily

**5. Hyperparameter Optimization**
Grid search over `numDisparities` and other parameters to find the combination that minimizes MAE/RMSE on the test image pair.

---

## Dataset

This notebook uses the **Middlebury Stereo Dataset**, a standard benchmark for stereo matching algorithms.

Download: [https://vision.middlebury.edu/stereo/data/](https://vision.middlebury.edu/stereo/data/)

After downloading, update the file paths in the notebook to point to your local dataset:

```python
# Replace with your local paths
left_image_path = "your_dataset_path/im0.png"
right_image_path = "your_dataset_path/im1.png"
gt_disp_path = "your_dataset_path/disp0.pfm"
```

If running on Google Colab, mount your Drive and update paths accordingly.

---

## Requirements

```
opencv-python
numpy
matplotlib
scikit-learn
```

Install with:

```bash
pip install opencv-python numpy matplotlib scikit-learn
```

---

## Key Findings

SGM produces visually coherent depth maps but diverges from ground truth in regions with:
- **Repetitive textures** — ambiguous pixel matching across stereo pairs
- **Occlusion boundaries** — pixels visible in one camera but not the other
- **Low-texture surfaces** — insufficient gradient information for reliable matching

Ground truth maps are captured with physical sensors, giving them higher precision than any image-based method. The error analysis quantifies this gap and the optimization step shows how parameter tuning can partially close it.

---

## Tech Stack

| | |
|---|---|
| Language | Python |
| Core Library | OpenCV (`cv2.StereoSGBM`) |
| Visualization | Matplotlib |
| Metrics | scikit-learn |
| Environment | Google Colab / Jupyter Notebook |

---

## License

MIT
