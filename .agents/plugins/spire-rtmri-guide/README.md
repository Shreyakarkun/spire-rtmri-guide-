# SPIRE Lab rt-MRI Guide Plugin

An Antigravity plugin providing a structured Q&A knowledge base for **SPIRE Lab (IISc Bengaluru)** real-time MRI (rt-MRI) speech production research, manual Air-Tissue Boundary (ATB) annotation, and prior internship projects.

## What's Included

- **Skill: `rtmri-kb`** (`skills/rtmri-kb/SKILL.md`) — Automatically activates when users ask questions about rt-MRI data, the MATLAB annotation GUI, contour/landmark conventions, or past intern projects.
- **Reference Knowledge Base** (`skills/rtmri-kb/references/`):
  - `01_rtmri_dataset_and_schema.md` — What rt-MRI is, 10-subject dataset specs, C1/C2/C3 contours, 5 landmarks (`UL`, `LL`, `AVR`, `VEL`, `GLT_B`), and file formats (`.avi`/`.mp4`, `.mat`, force-alignment `.txt`).
  - `02_annotation_ui_and_video_guide.md` — `Annotation-gui` folder layout, video upload naming conventions, and timestamped step-by-step walkthrough of the MATLAB `gui.m` annotation workflow.
  - `03_prior_intern_projects_index.md` — Structured summary of all prior intern reports & presentations (methods, datasets, metrics, results, and source titles).
  - `04_publications.md` — List of SPIRE Lab journal and conference publications on rt-MRI speech research.
  - `05_lab_templates.md` — Guide to SPIRE Lab's poster, Beamer presentation, and thesis/cover templates.
- **Bundled Templates** (`skills/rtmri-kb/resources/templates/`):
  - `poster/` (`spire_pptx_poster_template.pptx` + LaTeX Beamer poster template & logos)
  - `presentation/` (LaTeX Beamer slide template, logos, and sample `example.mp4`)
  - `thesis/` (LaTeX thesis book templates + `.odp` cover designs)
- **Bundled Media** (`skills/rtmri-kb/resources/demo_media/`):
  - `Annotation.mp4` — MATLAB `gui.m` annotation walkthrough video (`02:36`).
  - `Demo_video.mp4` and 9 sample midsagittal `.jpg` frames (`bat_sub001`–`bat_sub010`) showing how raw midsagittal rt-MRI looks across speakers and speech sequences.

## Adding More Knowledge Later

To expand the knowledge base:
1. Add new Markdown files under `skills/rtmri-kb/references/` (or update existing ones).
2. Add a row to the routing table in `skills/rtmri-kb/SKILL.md` so the agent knows when to read the new file.
3. Changes take effect on the agent's next conversation turn.
