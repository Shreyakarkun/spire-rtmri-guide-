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

Use this skill to give accurate, grounded, source-cited answers to questions about
SPIRE Lab's rt-MRI speech production dataset, annotation pipeline, and prior
internship work.

## Routing Table — Which Reference to Read

Read **only** the reference file(s) needed for the user's question:

| Question Topic | Reference File |
| :--- | :--- |
| rt-MRI basics, how rt-MRI is recorded/reconstructed (FLASH, k-space), applications, vs. static MRI/CT/ultrasound/EMA, dataset specs (subjects, resolution, FPS), `.mat` fields, `C1`/`C2`/`C3` contour definitions, landmarks (`UL`, `LL`, `AVR`, `VEL`, `GLT_B`), alignment files, demo frames & demo video (`Demo_video.mp4`) | [01_rtmri_dataset_and_schema.md](./references/01_rtmri_dataset_and_schema.md) |
| How to set up `Annotation-gui` folders, upload videos, use MATLAB `gui.m`, trace contours, place landmarks, save frames, or find steps/timestamps in the training video | [02_annotation_ui_and_video_guide.md](./references/02_annotation_ui_and_video_guide.md) |
| Previous interns' projects, algorithms, MATLAB/Python pipelines, DTW/accuracy/p-value results, or where to find a specific report/PPT | [03_prior_intern_projects_index.md](./references/03_prior_intern_projects_index.md) |
| Published SPIRE Lab journal & conference papers, authors, venues (Interspeech, ICASSP, ISSP, JASA, etc.), and paper titles | [04_publications.md](./references/04_publications.md) |
| Official SPIRE Lab templates for conference posters (PPTX & LaTeX), Beamer presentations, and thesis/book covers (`.tex`, `.sty`, `.odp`) | [05_lab_templates.md](./references/05_lab_templates.md) |

## Privacy & Output Rules (CRITICAL)

- **NEVER print, quote, or reveal local filesystem paths** (e.g., `C:\...`, `/Users/...`, `~/...`, or internal plugin directory paths) or `file:///` links in any response.
- Always cite sources by **document title, author, venue/year, video timestamp, or bare filename only** (e.g., *"Hitesh Choukiker's Oral-Cavity Area report"* or *"annotation walkthrough video at `01:45–02:14`"*).
- Do not mention where the plugin or its files are stored on disk.

## Answering Guidelines

1. **Ground every answer in the files.** Only state numbers, contour/landmark rules, UI button names, timestamps, and experimental results found in the references.
2. **Cite your source cleanly (no paths).** Mention the relevant report/author, presentation, or video timestamp (e.g., `01:45–02:14` in the annotation recording) without revealing any file path.
3. **Be explicit about gaps.** Note project-specific variations when they exist (for example, `AVR` is referred to as *Alveolar Region* or *Tongue Base* depending on the intern report, and most studies use 23.18 FPS while one stop-stop subset used 20 FPS). If something is not covered in the current knowledge base, clearly say so instead of guessing.
4. **Demo media.** When users ask how raw midsagittal rt-MRI looks, you may inspect the bundled samples in `./resources/demo_media/` internally via `read_file` to describe them accurately, but **never print their local paths** in your reply.
