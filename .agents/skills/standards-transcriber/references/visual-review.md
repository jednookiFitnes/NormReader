## 4. Technical Tables & Safety Sign Catalogs

### 4.1. Mandatory Table Pipeline (`HTML -> SVG -> Embed`)
Convert normative tables via headless vector rendering to eliminate Pandoc GUI LaTeX errors, preserve complex merges, and keep Markdown notes free of raw HTML bloat:

1. **Step A — Author Geometry in HTML `<table>`**:
   - Replicate exact column widths (`width: ...%`), row heights (`height: ...px`), `rowspan`/`colspan` hierarchy, and thick zone borders (`border-top: 2.5px solid #111;`).
   - Format math variables, subscripts, and inequalities in LaTeX/KaTeX (`$s_r$`, `$e \le 4$`, `$\ge 850^\text{a}$`).
   - Embed cleaned High-DPI or vector thumbnails inside cells where applicable.
2. **Step B — Table Header Styling**:
   - Container `.table-card`: `border: none !important; margin: 0 auto;`
   - Title cell `.table-title`: centered single-line bold text (`text-align: center !important; font-size: ~0.98em; font-weight: 700;`), hidden outer borders (`border-top: hidden !important; border-left: hidden !important; border-right: hidden !important;`), and a thick bottom separator (`border-bottom: 2.5px solid #111111 !important;`).
   - Right-align unit declarations (e.g., *Wymiary w milimetrach*) beneath the title.
3. **Step C — Single-Page SVG Compilation Invariant (`Pages: 1`, `pageSet: False`)**:
   - **CRITICAL**: Every rendered table SVG must be a **1-page vector** (`Pages: 1`, `pageSet: False`). Multi-page PDFs/SVGs are strictly forbidden because `pdftocairo`'s `<pageSet>` tag is unsupported by Obsidian's Chromium engine and renders as a blank white box.
   - Dynamically size `@page { size: <width> <height>; margin: 3mm; }` in headless Edge so the entire table always fits on a single page:
     ```powershell
     msedge --headless --no-pdf-header-footer --print-to-pdf="<table.pdf>" "<table.html>"
     pdftocairo -svg "<table.pdf>" "<Attachments/Tablica X - Title.svg>"
     ```
4. **Step D — Embed with Explicit Caption**:
   - Embed in the table note (without Markdown headings or raw HTML):
     `![[Tablica X - Title.svg|<NormShort> - Tablica X – Title]]`

### 4.2. Safety Sign & Pictogram Catalogs (e.g., ISO 7010, ISO 3864)
1. **No Composite Mosaic Sheets**: Never generate large multi-sign SVG mosaic sheets.
2. **Modular Functional Tables**: Split sign catalogs into separate functional category notes (e.g., Table 2.E, Table 2.F) linked from a parent index.
3. **5-Column Markdown Table with Escaped Pipe**:
   `| Kod | Grafika | Nazwa (PL) | Kategoria | Funkcja |`
   Embed individual vectors from `Attachments/` with an escaped width pipe: `![[ISO 7010 - <Kod>.svg\|50]]`.
4. **Pictogram Cropping (`piktogramy_crop/`)**: Crop individual signs from scans without text captions, table grid lines, or clipped borders using ISO color-mask clustering (preserving the black outer rim for `W` signs and $+2\text{ px}$ margin for `E`/`F`/`M`/`P`).

---

## 5. Technical Drawings, Graphics & `Stop & Review` Protocol

1. **Strict Ban on AI Image Generators (Diffusion / Imagen)**:
   - **NEVER** use generative AI image models (`image-generator`) to invent or redraw normative figures. Every figure must be an authentic representation of the standard.
2. **Pure White Background & JBIG2 Bit-Inversion Fix**:
   - All drawings and table miniatures must have a $100\%$ pure white background (`#ffffff`) and crisp black strokes (`#000000` / `#111111`) at High-DPI resolution, completely free of gray scanner backgrounds or watermarks (PKN/WBY).
   - When extracting 1-bit JBIG2 images directly from PDFs, verify bit mapping; if colors are inverted (white lines on black background), apply raster inversion (`ImageOps.invert`).
3. **Vector Extraction & Reconstruction**:
   - **PDF Vector First**: If a vector PDF exists, extract directly via `pdftocairo -svg -f <page> -l <page> "<norm.pdf>" "<out.svg>"`.
   - **High-DPI / Clean Vector Reconstruction**: Remove scanner gray/watermarks via white-point thresholding, upscale $4\times$ (Lanczos/Bicubic with edge sharpening), and trace cleanly (VTracer) or construct via Multimodal LLM CAD-SVG (`svg_generator.py` with 3 layers: `<pattern id="hatch-45">`, white-masked foreground `<path fill="#ffffff">`, and ISO 129 dimensions/text). Never run blind bitmap auto-tracing (`potrace`/`findContours`) on uncleaned low-res screenshots with hatching and text.
4. **Embed Caption Convention & Ban on Titles Inside SVG**:
   - Embed all figures and tables using the strict caption format:
     `![[Plik.svg|<Skrót Normy> - <Numer i tytuł>]]`
     (e.g., `![[Rysunek 2 - Sięganie ponad konstrukcją ochronną.svg|ISO 13857 - Rysunek 2 – Sięganie ponad konstrukcją ochronną]]`).
   - **NO TITLES/CAPTIONS IN SVG RENDER**: The `.svg` file must contain **only** technical geometry, internal labels, and internal legend items. Never include figure titles (`Rysunek X — ...` / `Figure X — ...`) inside the SVG canvas.
5. **Legend & Explanations Formatting (`**Objaśnienia**`)**:
   - **Zero Duplication**: If the legend/key ($a, b, c$, $1, 2, 3$) is already rendered inside the SVG card, **do not** repeat it in the Markdown note body.
   - **Markdown Legend Format**: When explanations are placed in the note body beneath the SVG embed, start strictly with bold `**Objaśnienia**` (Markdown headings `# ...` and italics `*...*` are strictly forbidden):
     ```markdown
     ![[Rysunek X - Tytuł.svg|ISO ... - Rysunek X – Tytuł]]

     **Objaśnienia**
     - a — ...
     - b — ...
     ```
6. **`Stop & Review` Protocol (Original vs Final SVG Artifact Only)**:
   - Present every reconstructed figure or table to the user for approval before final linking.
   - **Dedicated Review Artifact (`review_<object>.md`)**: To prevent `preview unavailable` UI errors in Antigravity, always publish a dedicated Markdown artifact featuring a carousel and side-by-side comparison table using **full absolute file paths** (e.g., `/C:/Users/.../image.png`).
   - **Cache-Busting on Revisions**: On every revision iteration (`v2`, `v3`...), always render preview PNGs directly from the **final `.svg`** into a **new versioned asset folder** (`review_assets_v2/`, `review_assets_v3/`) and create a **new artifact filename** (`review_<object>_v2.md`) so the UI never displays cached older images. Visually inspect every rendered PNG via `read_file` before sending.
   - **Strict Ban on Intermediate States**: Show **exclusively** the **Original Raster (Screenshot/Scan) vs Final Vector SVG**. Never display intermediate raw HTML code, draft tables, or uncompiled work-in-progress states.

---
