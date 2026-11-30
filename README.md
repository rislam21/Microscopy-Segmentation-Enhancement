# 🧫 Threshold, Sharpen, Detect: Segmentation & Enhancement of Microscopy Images

A practical comparison of the classic tools for **finding objects** and **enhancing details** in microscopy images: manual vs **automatic thresholding** (Otsu, Li, Yen, Triangle, Minimum), **noise-robust segmentation**, **nucleus segmentation** in a fluorescence image, **unsharp masking** implemented by hand, **Laplacian** detail enhancement and **edge and line detectors**.

**Alloy micrograph pipeline:** original → Otsu threshold → threshold with salt-and-pepper noise → median filter + threshold

![Threshold pipeline](images/alloy_threshold_pipeline.jpg)

## Highlights

**Automatic threshold methods disagree, and the histogram explains why:**

![Auto thresholds](images/auto_threshold_camera.jpg)
![Auto thresholds coins](images/auto_threshold_coins.png)

| Method | Idea | Camera | Coins |
|---|---|---:|---:|
| Otsu | maximise separation of two classes | 102 | 107 |
| Li | minimise cross-entropy | 79 | 95 |
| Yen | maximise entropic correlation | 146 | 110 |
| Triangle | single peak with a long tail | 42 | 80 |
| Minimum | valley between two smoothed peaks | 85 | 143 |

**Unsharp masking implemented by hand** (original + amount × (original − blurred)) closely matches `skimage.filters.unsharp_mask`:

![Unsharp](images/manual_unsharp_mask.jpg)

**A real-world lesson:** the Laplacian of a JPEG image shows a **regular 8 × 8 grid**, a JPEG compression artefact rather than biology. Use lossless formats for analysis.

<img src="images/laplacian_jpeg_artefacts.png" width="380">

## What's inside

| Part | Topic |
|---|---|
| 1 | Manual thresholding from the histogram (blobs) |
| 2 | Thresholding a two-phase alloy image; effect of noise; median vs Gaussian filtering |
| 3 | Comparison of 5 automatic threshold methods |
| 4 | Nucleus segmentation in the DAPI channel of a 3-channel fluorescence image |
| 5 | Unsharp masking, library vs manual implementation |
| 6 | Laplacian enhancement and kernel size (3×3, 5×5, 7×7) |
| 7 | Edge detection (Sobel, Prewitt) and line detectors on a 16-bit neuron image |

> **Note:** parts 4 and 7 were updated (nuclei are now segmented in the DAPI channel, and the 16-bit neuron image is scaled correctly). Their figures appear after running the notebook with the sample images in `data/`.

## Run it

```bash
pip install -r requirements.txt
# put the sample images in data/ (see data/README.md)
jupyter notebook segmentation_and_enhancement.ipynb
```

## Tech stack

Python · NumPy · SciPy (ndimage) · scikit-image · Pillow · tifffile · Matplotlib

## Part of a series

| Project | Topic |
|---|---|
| [bioimage-denoising-thresholding](https://github.com/rislam21/bioimage-denoising-thresholding) | Noise, filters and thresholds |
| [microscopy-segmentation-enhancement](https://github.com/rislam21/microscopy-segmentation-enhancement) | Automatic thresholding, sharpening, edge detection |
| [bioimage-morphology-lab](https://github.com/rislam21/bioimage-morphology-lab) | Morphology, skeletons, dot blot quantification, watershed |
| [multidimensional-bioimage-analysis](https://github.com/rislam21/multidimensional-bioimage-analysis) | 3D/4D hyperstacks, projections, cell tracking |

*Based on exercises from a university Bioimage Informatics course, extended into standalone projects.*
