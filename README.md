# Interactive Neurocognitive Model

Educational web app (no dependencies) for studying, practicing, and clinically simulating the neurocognitive model of language.

## Overview

This project is designed to support progressive learning across three levels:

1. **Study**: visual consolidation of model components.
2. **Test**: active-recall drag-and-drop practice.
3. **Clinical Case**: guided clinical reasoning in 3 steps (lesion, diagnosis, intervention).

Everything runs in a single file (`index.html`), making it suitable for classroom use, tutoring, or self-study.

## Main Features

- **3 pedagogical modes**: Study, Test, and Clinical.
- **3 model views**: General, Disorders, and Tasks/Rehabilitation.
- **Gamified scoring in Clinical mode**.
- **"Show correct answer" button in Clinical mode**, with a safe UX flow:
  - confirmation before reveal;
  - continue without scoring in the current phase;
  - visual highlight of the correct solution.
- **Locally persisted progress (`localStorage`)** to resume work in stages.
- **Laptop-friendly adaptive layout** with the diagram prioritized in the right panel.
- **Full-screen mode** for maximum readability.
- **No backend, no build step, no framework**.

## How to Run

### Option A: open directly

1. Download/clone the project.
2. Open `index.html` in a browser.

### Option B: local server (recommended)

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## How to Use

1. Choose the **mode** in the left panel.
2. Select the **model view** (General, Disorders, Tasks/Rehabilitation).
3. Use filters and interactions for the active mode.
4. Enable **Full screen** for better diagram readability.

### Clinical Mode Flow

1. **Step 1 - Lesion**: identify affected module(s) in the diagram.
2. **Step 2 - Diagnosis**: choose the correct disorder.
3. **Step 3 - Treatment**: select appropriate rehabilitation tasks.

If needed, use **"Show correct answer"** to continue studying without stopping the case.

## Publish on GitHub Pages

Because the project is static, it can be published in a few clicks:

1. Push the repository to GitHub.
2. Go to `Settings` -> `Pages`.
3. In `Build and deployment`, choose:
   - `Source`: **Deploy from a branch**
   - `Branch`: **main** (root)
4. Save and wait for the public URL to be generated.

The site will be available at an address like:

```text
https://<user>.github.io/<repository>/
```

## Technical Architecture

- **Stack**: HTML + CSS + vanilla JavaScript.
- **App state**: central `state` object.
- **Rendering**: `render*` functions by mode/panel.
- **Model layout**: slots positioned through `SLOT_DEFS`.
- **Pedagogical content**:
  - `MODELS` for terms by view;
  - `CASOS_CLINICOS` for symptoms, disorders, and tasks.

## Project Structure

```text
.
├── index.html
├── index.en.html
├── README.md
└── README.en.md
```

## Customization

To adapt content to your clinical/educational context:

- Update terms and mappings in `MODELS`.
- Edit cases in `CASOS_CLINICOS`.
- Adjust box positioning/sizing in `SLOT_DEFS`.
- Adjust styles and typography in the `<style>` block.

## Compatibility

- Recent Chrome, Edge, Firefox, and Safari.
- Laptop and desktop resolutions.
- Works offline after loading the file.

## Suggested Roadmap

- Export Clinical mode results (JSON/CSV).
- Case bank by difficulty.
- Instructor mode (sessions, attempt comparison).
- Internationalization (PT/EN).

## Contribution

Issues and Pull Requests are welcome for:

- UX/UI improvements;
- new clinical cases;
- pedagogical refinements;
- accessibility and performance.

## Credits and Contact

- Author: **Luis Simoes da Cunha**, (C) 2026.
- Full member of the Portuguese Psychologists Association (OPP).
- Professional registration **#189**.
- Specialist (OPP) in Clinical Psychology.
- Advanced Specialty (OPP) in Neuropsychology.
- For bug reports or improvement suggestions:
  - `luis.luiscunha.docencia@gmail.com`

## License

This project is licensed under the **MIT License**.
