# Optical Distortion Correction – Beaker Refraction Compensation

A MATLAB algorithm to correct for optical distortion caused by refraction through a curved glass beaker. Developed as part of a non-contact viscosity measurement system that uses image-based analysis of a spinning liquid surface profile.

The beaker's curved glass walls cause the checkerboard calibration grid (and the liquid surface) to appear shifted from its true physical position. This script quantifies that distortion, fits a correction model, and exports the calibration data for use in downstream analysis.

---

## Background

In this experiment, a metamaterial sensor detects permeability changes in a spinning liquid to measure viscosity. The liquid surface profile (vortex shape) is captured via camera, but the glass beaker introduces significant optical distortion — particularly in the vertical axis — which must be compensated before accurate height measurements can be extracted.

This script uses a paired reference image (no beaker) and distorted image (with beaker) of the same checkerboard grid to map and correct that distortion.

---

## Results

### Distortion Heatmap
The heatmap shows the magnitude of pixel shift (in pixels) at each point across the beaker. The central region of the beaker produces the highest distortion (~100px shift), visible as the red/warm cluster.

![Distortion Heatmap](Images/heatmap.png)

### Vertical Correction Curve
The correction curve plots the vertical pixel shift against measured Y-position, fitted with a 2nd-degree polynomial. This model is used to convert any measured pixel height back to its true physical height.

![Correction Curve](Images/correction_curve.png)

From the example calibration run, the correction equation was:

```
True_Y = Measured_Y + (-0.00026 × Measured_Y² + 0.58292 × Measured_Y - 368.461)
```

---

## How It Works

1. **Load images** — a reference image (no beaker) and a distorted image (with beaker) of the same checkerboard grid
2. **Manual point selection** — MATLAB's `cpselect` tool opens both images side by side; you click matching checkerboard corners in each image
3. **Calculate distortion** — the X and Y pixel shifts between matched points are computed, along with total Euclidean shift magnitude
4. **Visualise** — a heatmap of distortion magnitude is overlaid on the beaker image; a correction curve is fitted to the vertical shift data
5. **Export** — all calibration data is saved to a CSV, and the correction polynomial coefficients are printed to the console

---

## Requirements

- MATLAB (tested on R2023a+)
- Image Processing Toolbox (for `cpselect`, `imread`, `rgb2gray`)
- Curve Fitting / base MATLAB (for `polyfit`, `polyval`, `griddata`)

---

## Usage

1. Place your two images in the same folder as the script:
   - `IMG_6233.jpg` — Reference image (checkerboard **without** beaker)
   - `IMG_6232.jpg` — Distorted image (checkerboard **with** beaker)

   > You can rename these to anything — just update the filenames at the top of the script.

2. Run the script in MATLAB:
   ```matlab
   run('distortion_correction.m')
   ```

3. When `cpselect` opens:
   - Click a checkerboard corner in the **distorted** (left) image
   - Click the **matching** corner in the **reference** (right) image
   - Repeat for as many points as possible, focusing on the beaker region
   - Close the window when done

4. MATLAB will generate both plots and save the results to:
   ```
   Distortion_Calibration_Data.csv
   ```

5. The console will print the correction polynomial equation, e.g.:
   ```
   True_Y = Measured_Y + (-0.00026 * Measured_Y^2 + 0.58292 * Measured_Y + -368.46092)
   ```

---

## Output

### CSV — `Distortion_Calibration_Data.csv`

| Column | Description |
|---|---|
| `Seen_X` | X coordinate as seen through the beaker (distorted) |
| `Seen_Y` | Y coordinate as seen through the beaker (distorted) |
| `True_X` | True X coordinate from reference image |
| `True_Y` | True Y coordinate from reference image |
| `Shift_X` | Horizontal correction (pixels) |
| `Shift_Y` | Vertical correction (pixels) |
| `Total_Shift_Px` | Euclidean magnitude of total shift |

---

## File Structure

```
/
├── distortion_correction.m     # Main script
├── IMG_6233.jpg                # Reference image (no beaker)
├── IMG_6232.jpg                # Distorted image (with beaker)
├── images/
│   ├── heatmap.png             # Example heatmap output
│   └── correction_curve.png   # Example correction curve output
└── README.md
```

---

## Notes and Limitations

- More clicked points = better correction model; aim for even coverage across the beaker area, especially near the centre where distortion is highest
- The correction model is specific to your camera position and beaker geometry — recalibrate if either changes
- Only vertical (Y-axis) correction is fitted to a polynomial model, as this is the critical axis for vortex height measurement; X-axis shift data is exported to CSV but not modelled
- Point selection is manual, so repeatability depends on clicking accuracy
