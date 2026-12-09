# SPIRE Lab rt-MRI Guide

An AI knowledge base and Antigravity plugin for **SPIRE Lab (IISc Bengaluru)** real-time MRI (rt-MRI) speech production research, manual Air-Tissue Boundary (ATB) annotation, prior internship projects, and lab publications.

## How to Use

### Option 1: Antigravity *(Recommended)*
1. Clone this repository and open the folder in **Antigravity**.
2. The **`SPIRE Lab rt-MRI Guide`** plugin (`.agents/plugins/spire-rtmri-guide/`) loads automatically.
3. Ask questions in any chat — for example:
   - *"How do I annotate contours C1, C2, C3 and landmarks in the MATLAB GUI?"*
   - *"What are the rt-MRI dataset specifications (subjects, resolution, FPS, folder layout)?"*
   - *"Summarize the previous rt-MRI internship projects and key findings in SPIRE Lab."*
   - *"List SPIRE Lab's Interspeech and ICASSP publications on rt-MRI."*

### Option 2: Other AI Tools (Cursor, Claude Code, Gemini CLI, ChatGPT, NotebookLM)
- **Coding agents** (Cursor, Claude Code, Gemini CLI, Codex): Read the root `AGENTS.md` and the 4 guides under `.agents/plugins/spire-rtmri-guide/skills/rtmri-kb/references/`.
- **Web chatbots** (ChatGPT Custom GPT, Google NotebookLM, Claude Projects): Upload the 4 `.md` files from `.agents/plugins/spire-rtmri-guide/skills/rtmri-kb/references/`.

## What's Inside

- `.agents/plugins/spire-rtmri-guide/` — Complete Antigravity plugin bundle:
  - `skills/rtmri-kb/references/01_rtmri_dataset_and_schema.md` — rt-MRI fundamentals, 10-subject dataset specs, C1/C2/C3 contours, 5 landmarks (`UL`, `LL`, `AVR`, `VEL`, `GLT_B`), and file formats.
  - `skills/rtmri-kb/references/02_annotation_ui_and_video_guide.md` — `Annotation-gui` folder setup, pixel placement rules, and timestamped walkthrough of `Annotation.mp4`.
  - `skills/rtmri-kb/references/03_prior_intern_projects_index.md` — Summaries, methods, and results from prior intern reports and presentations.
  - `skills/rtmri-kb/references/04_publications.md` — SPIRE Lab journal and conference publications list.
  - `skills/rtmri-kb/references/05_lab_templates.md` — Official SPIRE Lab poster, Beamer presentation, and thesis/cover templates.
  - `skills/rtmri-kb/resources/demo_media/` — `Annotation.mp4`, `Demo_video.mp4`, and 9 sample midsagittal `.jpg` frames.
  - `skills/rtmri-kb/resources/templates/` — `poster/`, `presentation/`, and `thesis/` template files.
