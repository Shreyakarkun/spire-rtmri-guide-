# Real-Time MRI (rt-MRI) Basics, Dataset & Annotation Schema

## 1. What is Real-Time MRI (rt-MRI)?

*Sources: `Introduction to Real-Time MRI.txt`, `dataset_and_annotation.pptx`*

- **Definition**: Real-Time Magnetic Resonance Imaging (rt-MRI) is an advanced, non-invasive imaging technique (no ionizing radiation or invasive instruments; based on NMR of hydrogen atoms) that captures continuous, live "movies" of moving internal organs and tissues—such as the vocal tract during speech, a beating heart, or moving joints.
- **Comparison with Conventional MRI**: Unlike static MRI (which takes seconds or minutes for one image and requires the subject to hold still or hold their breath), rt-MRI uses rapid acquisition and reconstruction to capture many frames per second (~20–100+ FPS depending on setup) of natural anatomical motion.
- **Midsagittal Plane & Visual Contrast**:
  - A **midsagittal slice** is a central vertical slice from front to back showing lips, tongue, hard/soft palate, pharynx, jaw, and larynx in one view.
  - **Soft tissues** (tongue, lips, velum/soft palate, heart muscle) appear **bright / grey**.
  - **Air-filled cavities or bone** (oral cavity, pharynx, airway, trachea) appear **dark / black**.
  - **Air-Tissue Boundary (ATB)**: The sharp boundary between dark air and bright soft tissue, used to track vocal-tract geometry over time.

### What rt-MRI Data Consists Of
1. **Temporal Sequence of 2D Images**: Grayscale frames (typically midsagittal or multi-slice) captured at regular intervals.
2. **Synchronized Auxiliary Data**:
   - *Speech research*: Synchronized, noise-cancelled audio and time-aligned phoneme/word transcripts.
   - *Cardiac/medical*: ECG or respiratory signals.
3. **Derived Representations**: Air–tissue boundary (ATB) contours, anatomical landmarks, and area/motion trajectories.

### How rt-MRI Is Recorded & Reconstructed
1. **Scanner Setup**: Participant lies **supine** (on their back) with a specialized receiver coil (e.g., head-and-neck coil for speech, chest coil for cardiac).
2. **Rapid Data Acquisition**: Standard line-by-line k-space filling is too slow; rt-MRI uses fast pulse sequences (e.g., spoiled gradient-echo / **FLASH**) with **non-Cartesian k-space sampling** (radial or spiral trajectories) and **undersampling**.
3. **Audio & Sensor Sync**: Subjects wear ear protection; an MRI-compatible **optical or noise-canceling microphone** records speech, and adaptive filtering removes scanner noise.
4. **Image Reconstruction**: Undersampled frames are reconstructed using compressed sensing, parallel imaging, nonlinear/regularized iterative reconstruction, or deep learning, exploiting temporal continuity across neighboring frames.
5. **Spatial vs. Temporal Resolution Trade-off**: Higher frame rates (temporal resolution) generally reduce spatial detail per frame, while sharper spatial images reduce frame rate.

### Key Applications
- **Speech Production & Linguistics**: Studying articulator coordination (tongue, lips, jaw, velum, glottis), coarticulation, and cross-linguistic speech.
- **Clinical Speech & Swallowing**: Diagnosing/treating cleft palate, velopharyngeal insufficiency, dysphagia, and post-surgical speech rehabilitation.
- **Speech Technology & AI**: Articulatory-to-acoustic modeling, silent speech interfaces, visual speech synthesis, and speaker characterization.
- **Cardiology & Musculoskeletal / Interventional Imaging**: Real-time heart wall/valve/blood-flow evaluation without breath-holding, joint kinematics (knee, wrist, TMJ), and minimally invasive guidance.

### Why rt-MRI vs. Other Modalities
| Technique | Limitation | Why rt-MRI Is Better |
| :--- | :--- | :--- |
| **Conventional (Static) MRI** | Requires holding a posture or breath for several seconds; misses natural dynamics. | Captures continuous, natural motion in real time during running speech, breathing, or swallowing. |
| **X-Ray / Videofluoroscopy / CT** | Uses ionizing radiation, limiting scan duration and repeated use (especially in volunteers/children). | Zero ionizing radiation — safe for repeated or longitudinal studies. |
| **Ultrasound** | Sound waves are blocked by bone and air pockets, giving only partial views (e.g., tongue surface, not velum, pharynx, or lips). | Provides a complete, unobstructed view of both superficial and deep internal structures simultaneously. |
| **Electromagnetic Articulography (EMA)** | Tracks only a few small sensors glued onto the tongue/lips, which can interfere with natural speech and cannot reach deep structures. | Non-invasive (no sensors glued in the mouth) and images the full vocal tract including deep structures like velum, pharynx, and glottis. |

---

## 2. Core 10-Subject Dataset Specifications

*Source: `dataset_and_annotation.pptx` (Slides 1–5) & `RT_MRI_Document.pdf` / `RT-MRI_Presentation_Final_Manasa.pptx`*

| Property | Value |
| :--- | :--- |
| **Subjects** | **10 speakers**: 5 Female (`F1`, `F2`, `F3`, `F4`, `F5`) and 5 Male (`M1`, `M2`, `M3`, `M4`, `M5`) |
| **Subject Position** | **Supine** (lying on their back inside the MRI scanner) |
| **Imaging Plane** | **Mid-sagittal** |
| **Image Resolution** | **68 × 68 pixels** |
| **Spatial Resolution** | **2.9 × 2.9 mm² per pixel** |
| **Video Frame Rate** | **23.18 frames/s (FPS)** *(Note: one stop-stop intensity analysis subset in `STOP-STOP CONSONENT Phoneme detection.pdf` used 20 FPS / 50 ms per frame)* |
| **Videos per Subject (in 10-subject cohort)** | 14 videos per subject (140 videos total in Manasa's phoneme-ranking study) |

*Other dataset subsets seen in intern projects:*
- **ATB Prediction Challenge (Akshay)**: 39–40 manually annotated `.mat` files.
- **ATB Residual Learning (Samuel)**: 62 `.mat` files (54 train, 4 dev, 4 test).
- **Speaker Classification**: 84 speakers × 50 annotated frames each.
- **Voiced/Unvoiced Classification**: 20 MRI videos + paired audio recordings.
- **Stop-Stop Consonant Analysis**: TIMIT / USC speech data (`"your good pants"`, `"along wrapped in"`) across 25 subjects (and 4-subject / planned 75-subject circular-ROI follow-up).

---

## 3. Annotation Contours (`C1`, `C2`, `C3`) & Landmarks

Manual annotation in the MATLAB GUI produces **3 ordered 2-D `(x, y)` contours** and **5 anatomical point landmarks** per frame, saved into `.mat` files.

### Three ATB Contours

| Contour | MATLAB Field | GUI Color | Anatomical Region |
| :--- | :--- | :--- | :--- |
| **C1** | `contour1` | **Red** (`Contour1(RED)`) | **Upper vocal tract**: upper lip, hard palate, and velum superior boundary. |
| **C2** | `contour2` | **Blue** (`Contour2(BLUE)`) *(orange in some templates/plots)* | **Lower vocal tract / oral cavity inferior boundary**: lower lip, alveolar/sublingual region, tongue tip, tongue body/dorsum, down toward the pharyngeal region. |
| **C3** | `contour3` | **Green** (`Contour3(GREEN)`) | **Posterior airway & glottal region**: posterior pharyngeal wall and glottis airway boundary. |

### Five Anatomical Landmarks (Cyan Dots in GUI)

| Code | Meaning | Notes Across Reports & GUI Rules |
| :--- | :--- | :--- |
| **UL** | **Upper Lip** | Place at the **bottom-most, left-most pixel** of the upper lip contour (on/near C1). |
| **LL** | **Lower Lip** | Place at the **top-most, right-most pixel** of the lower lip contour (on/near C2). |
| **AVR** | **Alveolar Region / Ridge** | Place at the **beginning of the tongue** (anterior sublingual/alveolar crease); also referred to as *Alveolar Region*, *Alveolar Ridge*, or *Tongue Base* across reports. |
| **VEL** | **Velum Tip** | Place at the **tip of the velum** (posterior tip of the soft palate). |
| **GLT_B** / **GLTB** | **Glottis Begin** | Place at the **beginning of the glottis** on C3 (upper anchor for glottis endpoint detection). |

---

## 4. File Formats & Indexing Conventions

1. **RT-MRI Videos (`.avi` / `.mp4`)**:
   - Read in MATLAB via `VideoReader` or in Python via OpenCV (`cv2.VideoCapture`).
   - Frame-to-time approximation (when constant FPS): `t_f = (f - 1) / FPS` (1-indexed frame `f`).
2. **Annotation Files (`.mat`)**:
   - Loaded in Python using `scipy.io.loadmat`.
   - Each frame stores variable-length `N × 2` `(x, y)` coordinate arrays for `contour1`, `contour2`, `contour3` plus landmark coordinates.
   - **Important indexing note**: MATLAB uses **1-based indexing**, whereas Python uses **0-based indexing**; Python pipelines shift coordinates/indices by `-1` where needed.
   - **Important geometry note**: Contours are **ordered polylines** that can have multiple `y` values at the same `x` (curves/loops). **Never sort contour points by `x`**; remove only *consecutive* duplicate points so contour topology is preserved.
3. **Force-Alignment / Phoneme Timestamps (`.txt` / `.TextGrid`)**:
   - Maps phoneme labels to `[start_time, end_time]` in seconds (e.g., `sil 0.00 0.20`, `dh 0.20 0.27`, `ih 0.27 0.34`), or Praat `.TextGrid` files for phoneme/word boundaries.

---

## 5. Demo Midsagittal Frames & Video

Sample unannotated midsagittal rt-MRI media are bundled within the skill's `demo_media` resources so the agent can inspect how raw rt-MRI looks *(do not print local paths in user replies)*:

- **Demo Video (`Demo_video.mp4`, ~35 s, 1.4 MB)**:
  - Bundled asset: `Demo_video.mp4` (`../resources/demo_media/Demo_video.mp4`)
  - Shows a live grayscale midsagittal rt-MRI sequence with paired speech audio of VCV sequences (`"aatha uuthu iithi aasa uusu iisi aasha uushu iishi aama uumu iimi aana uunu iini aala uulu iili"`), clearly illustrating tongue, lip, velum, and pharyngeal wall motion against dark airway cavities.
- **Demo Subject Frames (9 `.jpg` frames from `/bvt/` `2drt_04_bvt_r2_video`, subjects `001`–`004`, `006`–`010`)**:
  - Bundled folder: `demo_media` (`../resources/demo_media/`)
  - Files:
    - `bat_sub001_2drt_04_bvt_r2_video.jpg`
    - `bat_sub002_2drt_04_bvt_r2_video.jpg`
    - `bat_sub003_2drt_04_bvt_r2_video.jpg`
    - `bat_sub004_2drt_04_bvt_r2_video.jpg`
    - `bat_sub006_2drt_04_bvt_r2_video.jpg`
    - `bat_sub007_2drt_04_bvt_r2_video.jpg`
    - `bat_sub008_2drt_04_bvt_r2_video.jpg`
    - `bat_sub009_2drt_04_bvt_r2_video.jpg`
    - `bat_sub010_2drt_04_bvt_r2_video.jpg`
  - Useful as visual examples showing inter-speaker anatomical variation (different head/jaw/tongue shapes and contrast across speakers) in midsagittal rt-MRI.
