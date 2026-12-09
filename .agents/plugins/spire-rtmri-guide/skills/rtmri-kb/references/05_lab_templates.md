# SPIRE Lab Official Templates (Posters, Presentations & Thesis)

*(Note: Cite templates by relative name and purpose only — never print host local filesystem paths.)*

All official SPIRE Lab templates are bundled inside `../resources/templates/`:

---

## 1. Conference Poster Templates (`templates/poster/`)

- **PowerPoint Poster Template**: `spire_pptx_poster_template.pptx` (inside `poster/`)
- **LaTeX Beamer Poster Template**: inside `poster/Latex/`
  - Main `.tex` file: `beamer_double.tex` (sample output: `beamer_double.pdf`)
  - Theme & style files: `beamerthemeSPIRE.sty`, `beamerposter.sty`
  - Logos included: `iisc_big.png`, `spire_logo_transparent.png`, `spire_logo_bullet_transparent.png`
  - Uses SPIRE Lab's custom theme (`\usetheme{SPIRE}`) with burnt-umber/sienna/burlywood palette and custom poster size (`width=90, height=185, scale=1.4` by default, with commented A0/A2/2A0 presets).

---

## 2. Presentation Slide Templates (`templates/presentation/`)

- **LaTeX Beamer Presentation Template**: inside `presentation/Latex/`
  - Main `.tex` file: `spire_beamer_template.tex` (sample output: `spire_beamer_template.pdf`)
  - Helper packages: `movie15.sty` (for embedding videos like `example.mp4`), `textpos.sty`
  - Logos & assets included: `spire_logo.png`, `iisc_logo.png`, `ee.png`, `video.png`, `example.mp4`
  - **Instructions in template**: Keep the style formatting block unchanged; only edit `\title`, `\author`, `\institute` details if needed, and `\date`, plus your presentation sections and slides. Automatically places the SPIRE Lab logo on the top-right of every slide and `SPIRE LAB, IISc, Bangalore` + slide number in the footer.

---

## 3. Thesis & Book Templates (`templates/thesis/`)

- **LaTeX Thesis Book (`thesis/thesis_book/`)**:
  - `first_page.tex` (`first_page.pdf`) — Generates the thesis title/first page.
  - `main_thesis.tex` (`main_thesis.pdf`) — Main thesis content (uses `ws-book9x6.cls`, includes `first_page.pdf`, Declaration, chapters, and bibliography styles `IEEEtran.cls` / `IEEEtran.bst`, `ws-book-har.sty`, `ws-book-thm.sty`, `ws-book-van.sty`, `ws-crop9x6.sty`).
  - `book_cover.tex` — Generates the book cover using designs in a `./cover` folder.
  - **Build workflow (from `thesis_book/README`)**:
    1. Run `first_page.tex` to generate `first_page.pdf`.
    2. Compile `main_thesis.tex` to produce `main_thesis.pdf`.
    3. Compile `book_cover.tex` to generate the book cover.
    4. After reviewer comments are finalized, merge `book_cover.pdf` with `main_thesis.pdf`.
- **Thesis Cover Designs (`thesis/thesis_cover/`)**:
  - OpenDocument Presentation (`.odp`) editable cover templates:
    - `thesis_cover.odp`
    - `book_cover_with_middle_strip.odp`
