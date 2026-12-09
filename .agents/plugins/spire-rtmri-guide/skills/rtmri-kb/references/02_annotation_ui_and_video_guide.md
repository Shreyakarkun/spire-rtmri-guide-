# MATLAB Annotation UI (`gui.m`) & Video Walkthrough

*Sources: Dataset & Annotation Guide presentation (Slides 1–19) and Annotation Walkthrough Video (`Annotation.mp4`, duration `02:36`, bundled in `../resources/demo_media/Annotation.mp4`)*

- **Bundled Video**: `Annotation.mp4` (in `../resources/demo_media/`)
- **Annotation Training Video (Google Drive)**: https://drive.google.com/file/d/1gG_cRl8tx5m85T57N6IMbKCYuxCjRVGW/view?usp=sharing

---

## 1. `Annotation-gui` Folder Structure & Setup

The MATLAB annotation workspace (`Annotation-gui`) contains:
- `annotation/` — Output directory containing 10 subject subfolders (`F1`–`F5`, `M1`–`M5`). Completed manual annotations are saved here as `.mat` files.
- `videos/` — Input directory containing the same 10 subject subfolders (`F1`–`F5`, `M1`–`M5`).
- `templates/` — Reference template images/annotations displayed in the left panel of the GUI.
- `gui.m`, `gui.fig`, `expt.m` — MATLAB GUI code and figure files.

### Video Upload Naming Rule
- Place the video to annotate (`.mp4` or `.avi`) inside `videos/<Subject>/` (e.g., `videos/F2/`).
- **The filename prefix must match the subfolder name** (e.g., `F2_403` inside `F2/`, or `F2_00.avi` inside `F2/`).

---

## 2. GUI Layout Overview

1. **Top-left**: **`Select subject`** dropdown (`F1`–`F5`, `M1`–`M5`, `Others`).
2. **Top-center**: **`save all and continue`** button.
3. **Top-right**: **`Select Contour`** dropdown (`Contour1(RED)`, `Contour2(BLUE)`, `Contour3(GREEN)`).
4. **Left Panel**: **Reference template** showing pre-annotated `C1` (red), `C2` (orange/red), `C3` (green) contours and cyan dots labeled `UL`, `LL`, `AVR`, `VEL`, `GLT_B`.
5. **Right Panel**: **Target video frame** to annotate (header shows `<filename> - <frame>(<index> out of <total>)`, e.g., `F2_00.avi - 32(1 out of 66)`).
6. **Bottom-right controls**:
   - **`Done Drawing Contour`** button
   - Landmark buttons: **`UL`**, **`LL`**, **`AVR`**, **`VEL`**, **`GLT_B`**

---

## 3. Exact Landmark Placement Rules

Place the 5 anatomical landmarks as follows (matching the cyan markers in the left template):

| Landmark | Placement Rule |
| :--- | :--- |
| **`UL` (Upper lip)** | Place at the **bottom-most, left-most pixel** of the upper lip contour. |
| **`LL` (Lower lip)** | Place at the **top-most, right-most pixel** of the lower lip contour. |
| **`AVR`** | Place at the **beginning of the tongue** (anterior sublingual/alveolar crease). |
| **`VEL` (Velum)** | Place at the **tip of the velum**. |
| **`GLT_B` (Glottis beginning)** | Place at the **beginning of the glottis** along the airway boundary. |

---

## 4. Important Rules & Quality Notes

1. **Always start from the first frame**: Whenever a new video is uploaded for annotation, make sure you begin at the **first frame** (`1 out of N`, e.g., `F2_01.avi - 32(1 out of 66)`).
2. **Keep contours smooth**: Avoid sharp or pointed contour markings — trace contours **as smoothly as possible** along the air–tissue boundary.
3. **Close/join each contour**: For each contour (`Contour 1`, `Contour 2`, `Contour 3`), trace from point **"A" to "B"**, **join the points** once the outline is complete, and then click **`Done Drawing Contour`**.
4. **Save confirmation & missing-landmark check**:
   - Clicking **`save all and continue`** pops up a confirmation dialog: *"Do you want to save finally?"* (`Ok` / `Cancel`).
   - If any of the 5 landmarks has not been marked, a warning pops up: *"Please finish the additional five point markers - UL, LL, AVR, GLTB, VEL"*.

---

## 5. Step-by-Step Walkthrough (With Video Timestamps)

Users can watch the training video (linked above) and follow these exact timestamps:

| Step | Video Timestamp | Action in `gui.m` |
| :--- | :--- | :--- |
| **1. Open & Select Subject** | `00:00 – 00:03` | Open `gui` in MATLAB and run it. In **`Select subject`**, pick the subject folder where your video was placed (e.g., `F2`). The left template and right target frame load side-by-side (`00:03`). |
| **2. Trace `Contour1(RED)`** | `00:05 – 00:44` | Ensure **`Select Contour`** is set to **`Contour1(RED)`** (`00:07`). Trace smoothly from **"A" to "B"** along the upper vocal tract air–tissue boundary, join the points, then click **`Done Drawing Contour`** (`00:42–00:44`) to commit the red contour (`00:45`). |
| **3. Trace `Contour2(BLUE)`** | `00:46 – 01:18` | Choose **`Contour2(BLUE)`** (`00:48`). Trace smoothly from **"A" to "B"** along the lower lip, tongue, and lower oral cavity (`00:52–01:15`), join the points, then click **`Done Drawing Contour`** (`01:16–01:17`). |
| **4. Trace `Contour3(GREEN)`** | `01:20 – 01:40` | Choose **`Contour3(GREEN)`** (`01:23`). Trace smoothly from **"A" to "B"** along the posterior pharyngeal wall / glottal region (`01:26–01:38`), join the points, then click **`Done Drawing Contour`** (`01:39–01:40`). |
| **5. Mark `UL`** | `01:45 – 01:51` | Click **`UL`**; click the **bottom-most, left-most pixel** of the upper lip. |
| **6. Mark `LL`** | `01:52 – 01:59` | Click **`LL`**; click the **top-most, right-most pixel** of the lower lip. |
| **7. Mark `AVR`** | `02:00 – 02:05` | Click **`AVR`**; click at the **beginning of the tongue**. |
| **8. Mark `VEL`** | `02:06 – 02:09` | Click **`VEL`**; click at the **tip of the velum**. |
| **9. Mark `GLT_B`** | `02:10 – 02:14` | Click **`GLT_B`**; click at the **beginning of the glottis**. |
| **10. Save & Next Frame** | `02:16 – 02:29` | Click **`save all and continue`** at top-center and confirm **`Ok`** (*"Do you want to save finally?"*) to save `.mat` data and advance to the next frame. |
| *(Folder view)* | `02:30 – 02:36` | Shows MATLAB editor with `gui.m` and the `Annotation-gui` folder tree (`annotation/`, `templates/`, `videos/`). |
