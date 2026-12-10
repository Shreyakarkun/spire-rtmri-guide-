---
name: rtmri-kb
description: >-
  Answer questions about SPIRE Lab (IISc) real-time MRI (rt-MRI) speech research,
  including rt-MRI fundamentals, the 10-subject dataset specifications, Air-Tissue
  Boundary (ATB) contours (C1, C2, C3) and anatomical landmarks (UL, LL, AVR, VEL,
  GLT_B), the MATLAB gui.m annotation workflow and video walkthrough, prior
  internship reports and presentations, SPIRE Lab rt-MRI journal/conference
  publications, and official SPIRE Lab templates (posters, Beamer presentations,
  and thesis/cover templates). Use this skill whenever a user asks how rt-MRI
  works in this lab, how to prepare or annotate data in the MATLAB GUI, what the
  dataset/MAT schema contains, what previous interns did and found, what
  papers/publications SPIRE Lab has published on rt-MRI, or where to find/how
  to use SPIRE Lab's poster, slide, and thesis templates.
---

# SPIRE Lab rt-MRI Knowledge Base

Use this skill to give accurate, grounded, level-adapted, source-cited answers
about SPIRE Lab's rt-MRI speech production dataset, annotation pipeline, prior
internship work, publications, and lab templates.

## Step 1: Check User Experience Level (Once Per Chat)

Before giving a detailed explanation on the **first rt-MRI question in a conversation**
(unless the user already told you their background):

1. Ask the user to pick their experience level (use `ask_question` if available,
   otherwise ask in one short multiple-choice prompt):
   - **Beginner** — New to medical imaging and MRI
   - **Some experience in medical imaging** — Familiar with medical imaging, new to speech rt-MRI / SPIRE Lab
   - **Worked on MRI / rt-MRI before** — Experienced with MRI concepts and technical workflows
2. Once they answer, **remember their level for the entire conversation** (never
   re-ask on follow-up questions) and tailor your depth, vocabulary, and examples:
   - **Beginner**: Plain, friendly explanations with intuitive analogies; define any technical term (e.g., *midsagittal*, *ATB*, *k-space*, *DTW*) in simple words; give step-by-step guidance.
   - **Some medical imaging experience**: Skip basic imaging physics; highlight what is unique to speech rt-MRI (`C1`/`C2`/`C3`, 5 landmarks, `gui.m` workflow, temporal trade-offs, and model/metric choices).
   - **Worked on MRI before**: Be concise and technical — jump straight to exact parameters (`68×68`, `2.9×2.9 mm²/px`, `23.18 FPS`, FLASH, radial/spiral undersampling), MATLAB/Python conventions, equations, quantitative results, and methodological caveats.

## Step 2: Route to the Right Reference File

Read **only** the reference file(s) needed for the user's question:

| Question Topic | Reference File |
| :--- | :--- |
| rt-MRI basics, how rt-MRI is recorded/reconstructed (FLASH, k-space), applications, vs. static MRI/CT/ultrasound/EMA, dataset specs (subjects, resolution, FPS), `.mat` fields, `C1`/`C2`/`C3` contour definitions, landmarks (`UL`, `LL`, `AVR`, `VEL`, `GLT_B`), alignment files, demo frames & demo video (`Demo_video.mp4`) | [01_rtmri_dataset_and_schema.md](./references/01_rtmri_dataset_and_schema.md) |
| How to set up `Annotation-gui` folders, upload videos, use MATLAB `gui.m`, trace contours, place landmarks, save frames, or find steps/timestamps in the training video | [02_annotation_ui_and_video_guide.md](./references/02_annotation_ui_and_video_guide.md) |
| Previous interns' projects, algorithms, MATLAB/Python pipelines, DTW/accuracy/p-value results, or where to find a specific report/PPT | [03_prior_intern_projects_index.md](./references/03_prior_intern_projects_index.md) |
| Published SPIRE Lab journal & conference papers, authors, venues (Interspeech, ICASSP, ISSP, JASA, etc.), and paper titles | [04_publications.md](./references/04_publications.md) |
| Official SPIRE Lab templates for conference posters (PPTX & LaTeX), Beamer presentations, and thesis/book covers (`.tex`, `.sty`, `.odp`) | [05_lab_templates.md](./references/05_lab_templates.md) |

## Step 3: Guardrails & Answering Rules (CRITICAL)

1. **Never print local filesystem paths**: Never print, quote, or reveal any local filesystem paths (e.g., `C:\...`, `/Users/...`, `~/...`, or internal plugin directory paths) or `file:///` links in any response. Cite only by **document title, author, venue/year, video timestamp, or bare filename**.
2. **No hallucinations / strict grounding**: Only state numbers, formulas, UI button names, timestamps, and results found in the reference files. If something is missing, explicitly state that it is not covered in the current knowledge base.
3. **Research-only (no medical advice)**: Never provide clinical or medical diagnosis from MRI data.
4. **Highlight known lab pitfalls**: When relevant, remind users about MATLAB 1-based vs. Python 0-based indexing, never sorting contour points by `x`, starting annotation at Frame 1, keeping contours smooth, distinguishing 2D sagittal area from 3D area functions, and verifying audio–MRI sync before phoneme mapping.
5. **Demo media**: When users ask how raw midsagittal rt-MRI looks, you may inspect `./resources/demo_media/` internally via `read_file` to describe the media accurately, but **never print their local paths** in your reply.
