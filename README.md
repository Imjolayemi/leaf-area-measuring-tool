# Leaf Area Measuring Tool

A classical computer vision tool built in Python and OpenCV to estimate the **2D projected surface area** ($\text{cm}^2$ and $\text{mm}^2$) of a leaf from a top-down RGB photograph using a flat calibration reference object of known physical dimensions.

> **Challenge Context:** Week 3 of an applied agricultural engineering series following Week 1 (*Crop Row Navigator*) and Week 2 (*Smart Irrigation Switch*).

![Leaf Area Segmentation and Calibration Summary](outputs/final_summary_visual.png)

---

## 1. Core Methodology

### Image Segmentation
Rather than relying on deep learning models or specialized phenotyping hardware, the pipeline separates the leaf and reference object from a plain contrasting background using classical color-space thresholding and contour filtering:
1. **Leaf Mask (HSV + Excess Green):** Converts BGR images to HSV (`H ∈ [25, 95]`, `S ≥ 35`, `V ∈ [5, 220]`) and combines them with the agronomic **Excess Green index** ($\text{ExG} = 2G - R - B > 6$) and green channel dominance ($G > R$) to isolate dark green leaf tissue while rejecting neutral dark surfaces.
2. **Reference Mask (Low-Brightness HSV):** Isolates the dark rectangular reference object (`S ≤ 180`, `V ≤ 135`) while explicitly excluding segmented leaf pixels.
3. **Morphological Cleanup & Contour Filtering:** Applies a $7 \times 7$ morphological closing and opening pass, extracts external boundaries (`cv2.RETR_EXTERNAL`), discards background noise below `1,000 px`, checks for touching/overlapping masks via dilation, and selects the largest contour for each object.

### Pixel-to-Area Calibration
Because raw pixel counts depend on camera distance and resolution, a flat reference object of known physical area ($A_{\text{ref, cm}^2} = W_{\text{ref}} \times H_{\text{ref}}$) establishes the spatial scale for each image:

$$\text{Scale (cm}^2/\text{px)} = \frac{A_{\text{ref, cm}^2}}{A_{\text{ref, px}}}$$

$$\text{Leaf Area (cm}^2) = A_{\text{leaf, px}} \times \text{Scale (cm}^2/\text{px)}$$

---

## 2. Dataset & Sample Verification

* **Sample Image (`data/raw/pepper_leaf_01.jpeg`):** Original top-down photograph (`1080 × 810 × 3` RGB) of a greenhouse bell pepper (*Capsicum annuum*) leaf captured by the author on a plain matte background.
* **Calibration Reference:** Flat black rectangular reference object measuring **$17.5\text{ cm} \times 9.5\text{ cm}$** ($166.25\text{ cm}^2$).
* **Measured Sample Result:**
  * **Reference Contour Area:** `161,670 px`
  * **Calibration Scale:** `0.001028 cm²/px`
  * **Leaf Contour Area (blade + petiole):** `49,808 px`
  * **Estimated 2D Leaf Area:** **`51.22 cm²` (`5,121.9 mm²`)**

---

## 3. Ground-Truth Accuracy & Sensitivity Analysis

### Ground-Truth Benchmark
Tested on a calibrated synthetic benchmark image (`100 px/cm`) containing a $3.0\text{ cm} \times 3.0\text{ cm}$ reference square alongside a $4.0\text{ cm} \times 5.0\text{ cm}$ ($20.00\text{ cm}^2$) green target:
* **True Area:** `20.00 cm²`
* **Measured Area:** `20.04 cm²`
* **Percentage Error:** **`0.20%`** *(minor difference caused by $7 \times 7$ morphological kernel corner rounding)*

### Sensitivity Testing (`pepper_leaf_01.jpeg`)
| Test Condition | Estimated Area ($\text{cm}^2$) | Difference vs. Baseline |
| :--- | :---: | :---: |
| Baseline (Original, `ExG > 6`) | 51.22 | +0.00% |
| Lighting `-15%` (Darker) | 50.50 | -1.41% |
| Lighting `+15%` (Brighter) | 51.18 | -0.08% |
| Camera Distance `0.75x` (Farther) | 50.46 | -1.48% |
| Camera Distance `1.25x` (Closer) | 51.12 | -0.20% |
| Threshold `ExG > 4` | 51.22 | +0.00% |
| Threshold `ExG > 10` | 51.17 | -0.10% |

---

## 4. Assumptions, Limitations & Measurement Scope

* **Planar & Overhead Geometry:** Assumes the camera is positioned perpendicular ($90^\circ$ top-down) above a flat surface and that the leaf and reference object lie in the same plane without touching or overlapping.
* **Diffuse Lighting & Flat Reference:** Harsh directional shadows, specular glare, or surface creases (such as minor fabric folds on a soft reference object) can slightly alter contour boundaries.
* **Petiole Inclusion:** The segmented leaf area (`51.22 cm²`) includes the attached petiole (stem); remove the petiole prior to imaging if blade-only area is required.
* **2D Projected Area Only (Strict Scope):** This tool measures **2D projected surface area only**. Curled or wilted leaves will underestimate true surface area, and 2D leaf area alone cannot diagnose plant health, nutrient status, biomass, or crop yield.

---

## 5. Project Structure & Reproduction Instructions

```text
leaf-area-measuring-tool/
├── data/
│   └── raw/
│       └── pepper_leaf_01.jpeg         # Top-down input image
├── notebooks/
│   └── leaf_area_exploration.ipynb     # Step-by-step code & Markdown lab log
├── outputs/
│   └── final_summary_visual.png        # 4-panel segmentation & calibration visual
├── src/                                # Source directory
├── .gitignore                          # Excludes .venv, temp files, and secrets
├── README.md                           # Project documentation
└── requirements.txt                    # Reproducible Python dependencies
```

### Setup & Run (Windows PowerShell)
1. **Clone the repository and enter the project folder:**
   ```powershell
   git clone [https://github.com/](https://github.com/)<your-username>/leaf-area-measuring-tool.git
   cd leaf-area-measuring-tool
   ```
2. **Create and activate an isolated virtual environment:**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
3. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```
4. **Run the notebook:**
   Open `notebooks/leaf_area_exploration.ipynb` in VS Code (or Jupyter), select the `.venv` Python kernel, and run all cells to reproduce the segmentation masks, accuracy verification, and `outputs/final_summary_visual.png`.