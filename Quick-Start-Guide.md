This guide will help you get started with the ContourJ plugin for active contours analysis.

_For more detailed information about the algorithms and methods, see the full documentation._

# Overview

`ContourJ` uses active contours (snakes) to refine and adjust contours based on image features.

![ContourJ Plugin GUI](https://github.com/Gonxolo/ContourJ/blob/master/docs/img/gui_0.1.0-dev.png)

The interface is organized into three main workflow steps and configuration panels, plus an optional advanced settings panel.

# Basic Workflow

On the left side of the interface, you'll find the three configuration panels.

![Left Side Panel](https://github.com/Gonxolo/ContourJ/blob/master/docs/img/leftPanel_0.1.0-dev.png)

## Step 1: Choose Your Input (Annotations Input Method)

First, decide where your initial contours will come from:

![Annotations Input Method](https://github.com/Gonxolo/ContourJ/blob/master/docs/img/panel1_0.1.0-dev.png)

- **ROI Manager** _(Recommended)_: Use contours from ImageJ's ROI Manager. This is the most common workflow.
- **Mask**: Use a binary mask image of you choosing (**Selected Mask**). Contours will be traced from the mask edges.

> ⚠ **Note.** If you select "ROI Manager", the plugin will process all annotations currently in your ROI Manager.

## Step 2: Select the Forces (Contour Adjustment Forces)

Choose what will drive your contour adjustments:

![Contour Adjustment Forces](https://github.com/Gonxolo/ContourJ/blob/master/docs/img/panel2_0.1.0-dev.png)

- **Use Internal Forces Only**: The contour adjusts based only on its own shape properties (elasticity, rigidity, viscosity). Good for maintaining regular shapes.

- **Use External and Internal Forces** _(Recommended)_: The contour responds to both image features (edges) and its own shape properties. This is the most powerful option for accurate segmentation.

> ⚠ **Note.** When using external forces, you'll need to specify a **Selected Source** - this is the image or stack that contains the features you want the contours to follow.

## Step 3: Configure Output Options

Select (any combination of) how you want to see and save your results:

![Output Options](https://github.com/Gonxolo/ContourJ/blob/master/docs/img/panel3_0.1.0-dev.png)

- **Preserve original input image**: If this option is selected the image/stack/hyperstack chosen as **Selected Source** (if any) will not be modified in any way. Instead a copy of it will be created and the results will be displayed over it.
- **Add resulting contours to ROI Manager**: If this option is selected then the resulting contours will be added as ROIs to the ROI Manager.
- **Preserve original annotations**: If this option is selected the original ROIs will be preserved on the ROI Manager. (Otherwise they will be deleted).
- **Image with overlay**: Creates a new image with the resulting contours as an overlay.
- **Export results to...**: Exports results to chosen file/s format/s (.roi/.zip, .csv, or .txt)

# Running the Plugin

**Click the green "Run" button**: The plugin will process your contours and display progress in the Status Frame.

![Run Button](https://github.com/Gonxolo/ContourJ/blob/master/docs/img/runBtn_0.1.0-dev.png)

# Quick Example Workflow

**For beginners, try this simple workflow:**

1. Open an image in ImageJ/Fiji
2. Draw a rough contour around your object using any ROI tool (polygon, freehand, etc.)
3. Add it to the ROI Manager (press `t` or use `Analyze > Tools > ROI Manager`)
4. Open ContourJ plugin
5. Select "ROI Manager" in Step 1
6. Select "Use External and Internal Forces" in Step 2
7. Choose your image as the "Selected Source"
8. Keep all default settings
9. Check "Preserve original input image" and "Add resulting contours to ROI Manager"
10. Click **Run**

Your contours will be adjusted to fit the edges in your image!

# Advanced Settings (Optional)

On the right side of the interface, you'll find advanced parameters.

![Advanced Settings (Optional)](https://github.com/Gonxolo/ContourJ/blob/master/docs/img/advPanel_0.1.0-dev.png)

For most users, the default values work well, but here's what they control:

## Contours Shape (Internal Forces)

These parameters control how the contour behaves physically:

![Contours Shape (Internal Forces)](https://github.com/Gonxolo/ContourJ/blob/master/docs/img/advPanelInt_0.1.0-dev.png)

- **Elasticity**: How stretchy the contour is (like a rubber band).
  - **Higher values:** Contour resists stretching, stays smooth.
  - **Lower values:** Contour can stretch freely to fit jagged edges.
  - **Range:** `[1e-4, 10.0]`
  - **Step:** `1e-4`
  - **Default:** `0.5`
- **Rigidity**: How stiff the contour is (like a wire).
  - **Higher values:** Contour resists bending, stays straight.
  - **Lower values:** Contour bends easily to follow curves.
  - **Range:** `[1e-4, 10.0]`
  - **Step:** `1e-4`
  - **Default:** `0.5`
- **Viscosity**: How fast the contour moves (like honey vs water).
  - **Higher values:** Contour moves slowly, avoids overshooting edges.
  - **Lower values:** Contour moves quickly, but might jitter.
  - **Range:** `[1e-4, 10.0]`
  - **Step:** `1e-4`
  - **Default:** `0.5`

## Gradient Flow (External Forces)

These control how the contour responds to image features:

![Gradient Flow (External Forces)](https://github.com/Gonxolo/ContourJ/blob/master/docs/img/advPanelExt_0.1.0-dev.png)

- **Edge Pull Strength**: How strongly contours are "pulled" toward edges.
  - **Higher values:** Contour snaps tightly to bright/dark edges.
  - **Lower values:** Contour ignores faint edges.
  - **Range:** `[0.0, 10.0]`
  - **Step:** `1e-4`
  - **Default:** `0.5`
- **Smoothness Control**: Balances "smoothing noise" vs. "detecting sharp edges".
  - **Higher values:** Smoothes out noise but misses fine details.
  - **Lower values:** Detects tiny edges but also picks up noise.
  - **Range:** `[1e-1, 10.0]`
  - **Step:** `1e-1`
  - **Default:** `0.5`
- **Vector Field Iterations**: Iterations to refine the force field that guides the contour towards edges.
  - **Range:** `[1, 1e3]`
  - **Step:** `1`
  - **Default:** `25`

## Stopping Criteria

These determine when the algorithm stops refining:

![Stopping Criteria](https://github.com/Gonxolo/ContourJ/blob/master/docs/img/advPanelStop_0.1.0-dev.png)

- **Maximum Iterations**: Maximum number of times the contour is adjusted to find the best fit around the structure.
  - **Range:** `[1, 1e5]`
  - **Step:** `1`
  - **Default:** `100`
- **Convergence Metric**: Metric to measure whether the contour has stopped changing significantly, meaning it has found a stable shape.
  - **Available Metrics:**
    - `Average Distance`
    - `Average Distance/Perimeter`: Average Distance divided over Contour Perimeter
    - `Hausdorff Distance`
    - `L1 Norm`
    - `L2 Norm`
    - `L-infinity Norm`
  - **Default:** `Average Distance`
- **Convergence Threshold**: How much movement in pixels (`px`) is acceptable before the contour is considered stable​.
  - **Range:** `[1e-1, 10.0]`
  - **Step:** `1e-1`
  - **Default:** `0.5`

## Save/Load Parameters

Use the buttons at the bottom of the advanced settings panel to save your favorite configurations or load previously saved ones.

![Save/Load Parameters](https://github.com/Gonxolo/ContourJ/blob/master/docs/img/advPanelBtns_0.1.0-dev.png)

# Need Help?

- Hover over the ℹ️ icons next to any parameter for more information

---

_For more detailed information about the algorithms and methods, see the full documentation._
