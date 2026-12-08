# TN State Board Maths Lesson Plan Creator (6th – 10th Std)

A ready-to-host Progressive Web App (PWA) for Tamil Nadu SCERT Samacheer Kalvi Mathematics teachers (6th to 10th Standard) supporting **Tamil Medium** and **English Medium**, **TIGER** and **Four-Fold** methodologies, KaTeX math rendering, inline editing, and exact 4-page A4 printing.

## Key Features
- **Full Curriculum Coverage (6th – 10th Std)**: Term-wise chapters and subtopics with textbook page, example, and exercise references.
- **Authentic Tamil Medium Terminology**: Complete Samacheer Kalvi Tamil mathematical terms (*அடைவுப் பண்பு, பரிமாற்றுப் பண்பு, சேர்ப்புப் பண்பு, பங்கீட்டுப் பண்பு, கூட்டல் சமனி, பெருக்கல் சமனி, கூட்டல் நேர்மாறு, பெருக்கல் நேர்மாறு*, etc.).
- **Desktop & Chrome Print-Ready**:
  - Works seamlessly with both the in-app **Print Section / Print Chapter / Print Whole Book** buttons and native **`Ctrl+P` / `Cmd+P`**.
  - Relative `em`-based auto-fit scaling prevents bottom or side text clipping on A4 pages.
  - Sticky scrollable sidebar and preview zoom controls (`82% / 92% / 100%`) for laptops and desktops.
- **Offline PWA Support**: Installable on Chrome, Edge, and Android via GitHub Pages or Netlify.

## Deploy to GitHub Pages
1. Create a new repository on GitHub (e.g., `tn-maths-lesson-plan`).
2. Upload all files from this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`, `.gitignore`) to the `main` branch.
3. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)`** and click **Save**.
4. Open your live `https://<username>.github.io/<repo-name>/` URL in Chrome.

## Chrome Print Tips (Best Results)
- Paper size: **A4**
- Layout: **Portrait**
- Margins: **Default** (or **Minimum**)
- Options: Uncheck **Headers and footers** for a clean full-border print; check **Background graphics** if you want light grey table headers.
