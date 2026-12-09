# Prior Intern Projects & Reports Index (SPIRE Lab, IISc)

*(Note: Cite projects by title, author, and report/presentation filename only — never print local filesystem paths.)*

---

## 1. Oral-Cavity Area Analysis & Maximum Acceleration Detection
- **Author / Mentors**: Hitesh Choukiker (Mentor: Shreya Karkun; Supervisor: Prof. Prasanta Kumar Ghosh)
- **Source Documents**:
  - `RT_MRI_Oral_Cavity_Internship_Project_Report.pdf`
  - `RT_MRI_Oral_Cavity_Internship_PPT.pdf`
- **Objective**: Compute a reproducible 2D oral-cavity area time series `A(t)` from annotated `C1`, `C2`, `C3`, `UL`, `LL`, `VEL` data in MATLAB and detect the frame of maximum area acceleration (`max(a_k)` and `max(|a_k|)`).
- **Methodology & MATLAB Pipeline**:
  1. **Validation & Preprocessing** (`validateContour`, `removeConsecutiveDuplicates`): Remove *only* consecutive duplicates; preserve traversal order (do not sort by `x`).
  2. **Anterior Endpoints**: Midpoint reference `L = (UL + LL) / 2`; `UL` = nearest point on `C1` to `L`, `LL` = nearest point on `C2` to `L`.
  3. **Posterior Endpoint (`EP` on `C2`)**: Find nearest `C1` point `i*` to manual `VEL` (`Vm`), estimate incoming `C1` tangent `t = (C1(i*+1) - C1(i*-1)) / norm`, normal `n = [-t(2), t(1)]`, construct cutting line `l(mu) = Vm + mu * n`, compute signed position `g_j = (q_j - Vm)·t` on `C2`, detect bracket `g_j * g_{j+1} <= 0`, and interpolate `eta = g_j / (g_j - g_{j+1})`, `EP = q_j + eta*(q_{j+1} - q_j)`.
  4. **Area & Derivatives**: Close polygon `areaPoly = [upperArc; flipud(lowerArc)]` (`C1` from `UL` to `VEL`, `C2` from `LL` to `EP`), compute `polyarea`, then discrete velocity `v(t)` and second difference `acc = diff(A, 2)`.
- **Sample Results (`M2_034_temp.mat`, 62 frames)**:
  - Valid oral area on 62/62 frames (frame 18 flagged for `C2 START` visual review).
  - Area range: min `61.44 px²` (frame 54 in PPT), max `161.18 px²` (frame 7).
  - PPT run: max positive acceleration `+8.69 px²/frame²` at frame 18 (exploratory phoneme `/s/` at `0.733 s`); max absolute acceleration `14.28 px²/frame²` at frame 6 (`-14.28`, `/b/`). Earlier indexfix run reported `+75.47 px²/frame²` at frame 34.
  - **Caution**: Do not equate 2D sagittal polygon area with 3D vocal-tract area functions; verify audio–MRI synchronization before confirming phoneme labels.

---

## 2. Maximum-Change Frame & Phoneme Ranking (Symmetric Chamfer Distance)
- **Author**: Manasa
- **Source Documents**:
  - `RT_MRI_Document.pdf`
  - `RT-MRI_Presentation_Final_Manasa.pptx`
- **Dataset**: 10 subjects (`F1`–`F5`, `M1`–`M5`), 14 videos per subject (140 videos total), `23.18 FPS`, `.avi` + `.mat` + force-alignment `.txt`.
- **Methodology**:
  1. Compute **Symmetric Chamfer Distance** on **`C2`** across every consecutive frame pair `t -> t+1` (averages nearest-neighbor Euclidean distances `A -> B` and `B -> A`, needing no 1-to-1 point correspondence).
  2. Convert frames to time `t_f = (f - 1) / FPS` and map to force-alignment phoneme intervals.
  3. **Silence (`sil`) exclusion rule**: Skip `"sil"` frame pairs when selecting each video's maximum-change event; pick the largest non-silence change.
  4. Aggregate per subject and across Female vs. Male cohorts.
- **Key Findings**:
  - Across all 140 videos (10 speakers), diphthong **`/ay/`** is the most frequent maximum-change phoneme overall (`5/10` subjects: `3/5` Female, `2/5` Male).
  - Other recurring max-change phonemes across subjects include `/ae/` (3 subjects), `/ah/` (3 subjects), `/l/` (2 subjects).

---

## 3. ATB Contour Prediction Challenge — Classical Per-Point Ridge Regression
- **Author**: Akshay Gowda HK (Mentor: Shreya Karkun; Prof. Prasanta Kumar Ghosh)
- **Source Documents**:
  - `ATB_challenge_report.pdf`
  - `ATB_challenge_presentation.pdf`
- **Task & Constraint**: Predict target contour `Î(t)` (`100 × 2`) using **strictly only** `I(t-n)` and `I(t+n)` (no intermediate frames) for `n = 1, 2, 3, 4, 5` on 39–40 `.mat` files. Evaluated using normalized Dynamic Time Warping (`DTW / 100`) vs. baseline `0.5*(I(t-n) + I(t+n))`.
- **Methodology**:
  - Arc-length resample contours to `100` points -> flatten to `200`-D vector.
  - Solve 200 independent per-coordinate ridge problems (`W` shape `(200, 2)`, `lambda = 0.01`) vectorized via `np.einsum`, followed by temporal smoothing `[0.25, 0.50, 0.25]` (`training_model.py`, `predict.py`).
- **Key Findings**:
  - Learned weights converge near `[0.50, 0.50]`, showing motion between `t-n` and `t+n` is largely linear; neural nets/LSTMs/Transformers overfit on 39–40 files.
  - Achieves **1%–8.28% DTW improvement** over baseline (best at `n=1`: `C3` `8.28%`, `C1` `7.82%`, `C2` `4.14%`). `C2` is consistently hardest due to jaw rotation/translation and lip deformation. (Allowing all intermediate frames `[t-n..t+n]` previously gave ~15% gain, vs. ~3.5%–6.6% under the strict 2-frame rule.)

---

## 4. ATB Contour Prediction — Hybrid Residual Deep Learning
- **Author**: Samuel S (Mentors: Mrs. Shreya, Ms. Sanika; Guide: Dr. Prasanta Kumar Ghosh)
- **Source Documents**:
  - `Report.pdf`
  - `Spire presentation  samuel.pptx`
- **Dataset**: 62 annotated `.mat` files (54 train, 4 dev, 4 test -> 73,055 triplets per contour); 100-point arc-length resampling, mean/std normalization, augmentation (rotation `±2°`, translation `±0.01`, scale `0.995–1.005`).
- **Architecture (`Final = Linear + alpha * Predicted_residual`)**:
  - **Contour 1**: **1D CNN** (`4 -> 64 -> 128 -> 64 -> 2`), `alpha = 0.3`, loss `Huber + 0.1*Smooth + 0.025*SoftDTW`, lr `5e-5`.
  - **Contour 2**: **Motion-augmented dilated TCN** (8 input channels incl. motion/velocity, dilations 2, 4, 8), `alpha = 0.4`, loss `Huber + 0.18*Smooth + 0.005*SoftDTW`, lr `1e-4`.
  - **Contour 3**: **Residual MLP** (`400 -> 512 -> 256 -> 200` + shortcut `400 -> 200`), `alpha = 0.1`, loss `Huber + 0.01*Smooth`, lr `5e-5`.
- **Key Findings**:
  - Beats linear baseline across `n=1..5` in average DTW (at `n=1`: `C1` 39.34 vs 47.30; `C2` 66.19 vs 82.81; `C3` 27.15 vs 39.25). `C2` gains the most points (16–22 pts); win rates over linear baseline are `55.1%` (`C1`), `56.3%` (`C2`), `40.4%` (`C3`).

---

## 5. Automatic Identification of the Glottis
- **Author**: Tanmay Shukla (Mentor: Mrs. Shreya Karkun; Guide: Dr. Prasanta Kumar Ghosh)
- **Source Documents**:
  - `Tanmay rtMRI Report.pdf`
  - `rt_MRI_latex_ppt (1).pdf`
- **Methodology**:
  - Extracts `contour3` and `GLTB` (correcting MATLAB 1-based -> Python 0-based indexing).
  - Preprocesses via `densify_contour()` (midpoint insertion) and `filter_outliers()` (median spacing threshold).
  - Restricts search below `GLTB` horizontal line and left of `GLTB` vertical line; scans downward row-by-row forming rectangular ROI `ABCD` and selects the contour point whose **net pixel balance** (left negative vs. right positive) is closest to zero.
  - Enforces a **temporal glottis-length constraint** (`prev_length`, `prev_prev_length`) to reject sudden abnormal jumps.
- **Results (28 test videos)**: 13 videos at ~90% accuracy, 10 at ~85%, 4 at ~80%, 1 (`M4_401`) at ~70%.

---

## 6. Voiced vs. Unvoiced Frame Classification
- **Author**: Pradyumna G Nadiger (Mentors: Prof. Prasanth Kumar Ghosh, Shreya S Karkun)
- **Source Documents**:
  - `report (1).pdf`
  - `PPT.pptx`
- **Methodology**:
  - Uses 20 paired audio + rt-MRI recordings.
  - **Audio**: Extract pitch in Praat -> sine-function thresholding -> binary labels (`1 = Voiced`, `0 = Unvoiced`).
  - **Video**: Extract frame-level visual/motion features from `68×68` frames (mean, std, RMS, entropy, frame difference, optical flow, edge density, GLCM contrast/correlation/energy/homogeneity, median, skewness, kurtosis).
  - **Model**: Random Forest classifier evaluated with 20-fold Leave-One-Recording-Out CV; saved as `.pkl` for inference with per-frame confidence.
- **Result**: **76.45%** overall classification accuracy across 20 folds.

---

## 7. ATB Contour-Based Speaker Classification
- **Source Document**: `ATB-Contour Based Speaker Classification.pdf`
- **Dataset**: 84 speakers × 50 frames each (`contour1`, `contour2`, `contour3` from `.mat`).
- **Approaches & Test Accuracy**:
  - **ResNet-18 (on 224×224 RGB Matplotlib contour plots, 10 epochs)**: `97.65%` (5 train/5 val/40 test), `99.72%` (10/10/30), `99.88%` (30/10/10) + Grad-CAM explainability. Single-contour 50-epoch ResNet: `C2` `98.57%`, `C1` `95.48%`, `C3` `94.17%`.
  - **4-layer BiLSTM (padded `(200, 2)` coords, 50 epochs)**: `15.36%` (5/5/40), `32.74%` (10/10/30), `77.74%` (30/10/10).
  - **BiLSTM + Simple Attention**: `35.21%` (5/5/40), `83.21%` (10/10/30), `95.12%` (30/10/10 at 50 ep), `97.38%` (100 epochs).

---

## 8. Stop-Stop Consonant Production (`/p/d/` & `/d/p/`) & Automated Frame Matching
- **Lalit Singh Kharayat — Stop-Stop Consonant Study** (`IISc_Documentation.pdf`):
  - Analyzes labial `/p/` and alveolar `/d/` stops in `"your good pants"` (`/u/d/p/a`) and `"along wrapped in"` (`/a/p/d/i/`) across 25 subjects using TIMIT/Praat `.TextGrid` (`t1`–`t4`), `SSI.gui` + `new_GUI`, Euclidean distances (`UL-LL`, `TT-POC`), spline smoothing, and t-tests (`tow1-tow2` diff `p = 0.9164` not sig; `TT_POC` pre/post velocity `p = 0.0475` significant; `UL_LL` velocity `p = 0.0607`).
- **Circular ROI Inverse-Intensity Closure Detection** (`STOP-STOP CONSONENT Phoneme detection.pdf`):
  - Constructs fixed circular ROIs around avg `UL–LL` (for `/p/`) and avg `POC` (for `/d/`), tracking inverse intensity dips and slope-based closure intervals (`T3` vs `T6` at 20 FPS / 50 ms per frame) on subjects 3, 7, 15, 17.
- **Automated Frame Matching for Contour Transfer** (`Automating contour selection for accelerated rtMRI ATB segmentation.pdf`):
  - Transfers annotations from `F1_01..F1_05, F1_391, F1_392` to unannotated `F1_027` via **SSIM** vs **VGG16 (`block5_pool` + cosine similarity)** + **Active Contours (Snakes)** refinement, plus SSIM vs Average Hausdorff Distance (AHD) analysis (82% of frame pairs cluster at SSIM `0.65–0.85`, AHD `1.5–4.2 mm`).
