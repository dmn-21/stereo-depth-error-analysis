# Stereo Depth Error Analysis

How does depth estimation error change as objects move farther from a stereo camera pair?

Daniel Nikolov · Autonomous Perception

This experiment uses OpenCV StereoSGBM to estimate depth from rectified RGB images in the DSEC sequence `zurich_city_01_a`. LiDAR-derived reference disparity is used only for evaluation.

## Video Demonstration

Stereo depth estimation and LiDAR-based error evaluation
using real-world driving data.



https://github.com/user-attachments/assets/bde51c7f-9310-450d-84e6-fda1706e5b94


## Experimental Overview

![Stereo Depth Error Analysis](assets/stereo-depth-error.png)


## Results

Mean absolute error rose from **0.144 m at 5–10 m** to **3.115 m at 40–50 m**.

| Reference depth | MAE | Median absolute error | 95th percentile |
|---|---:|---:|---:|
| 5–10 m | 0.144 m | 0.089 m | 0.308 m |
| 15–20 m | 0.505 m | 0.330 m | 1.154 m |
| 25–30 m | 1.168 m | 0.773 m | 2.659 m |
| 40–50 m | 3.115 m | 1.993 m | 7.267 m |

The full run compared 45,192,621 pixels across 341 synchronized pairs. StereoSGBM returned positive disparities at 92.80% of valid reference pixels. Errors are reported only where both measurements were valid.

## Why depth error grows

For focal length $f$, baseline $B$ and disparity $d$, depth is $Z=fB/d$. A small disparity error propagates approximately as

$$
|\Delta Z| \approx \frac{Z^2}{fB}|\Delta d|.
$$

With approximately constant disparity uncertainty, doubling depth should roughly quadruple the absolute error. The fitted power law for this sequence was

$$
\mathrm{MAE}(Z)=0.00128592 Z^{2.052739}.
$$

The fit used 46 equally weighted one-meter bins through 50 m, with mean reference depth as each bin's predictor. The in-sample R² was 0.994666. This describes the binned means for one drive. Individual pixels are spatially and temporally correlated, and results may differ across scenes or calibration settings.

## Run locally

Use Python 3.11 in a virtual environment. From the experiment directory (01-stereo-depth-error-analysis), run:

```bash
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open the analysis notebook and select the kernel for this environment. The notebook uses the `Python (Autonomous Perception)` kernel.

### Data

Download [DSEC training sequence zurich_city_01_a](https://dsec.ifi.uzh.ch/dsec-datasets/download/). Put the following files in a folder named `data` beside the notebook. Keep the sequence prefixes. The notebook extracts the archives.

```text
data/
  zurich_city_01_a_calibration.zip
  zurich_city_01_a_disparity_image.zip
  zurich_city_01_a_disparity_timestamps.txt
  zurich_city_01_a_image_timestamps.txt
  zurich_city_01_a_images_rectified_left.zip
  zurich_city_01_a_images_rectified_right.zip
```

Run the cells in order. For analysis only, stop after section 20. Section 21 renders frames 450–680 at 10 fps and writes an 11.6-second clip to `output/stereo_depth_analysis.mp4`. Rerunning the export replaces the local clip.Video generation and playback cells are commented out by default. Uncomment them to generate and preview the video locally.

## Attribution

DSEC by Mathias Gehrig, Willem Aarents, Daniel Gehrig and Davide Scaramuzza (2021). [Dataset](https://dsec.ifi.uzh.ch/) · [Paper](https://doi.org/10.1109/LRA.2021.3068942) · [Data format](https://dsec.ifi.uzh.ch/data-format/)

The source imagery and adapted visualizations are shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Daniel Nikolov processed the stereo pairs and added depth maps, error maps and metric overlays.
