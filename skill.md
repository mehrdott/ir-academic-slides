name: ir-academic-slides
description: Creates Persian academic PowerPoint (.pptx) and landscape slide PDF presentations following strict Iranian university standards (RTL layout, B Titr/B Nazanin/Times New Roman fonts, pure white background, black text, strict single-topic slide pacing, mandatory visuals, numbered continuation titles, and page numbers). Use when the user asks to create, design, outline, or convert a paper, article, thesis, or seminar into an academic PowerPoint (.pptx) or slide PDF presentation in Persian or for Iranian universities.
​<!-- ... existing code ... -->
​Visual & Image Standards (Mandatory)
​Visuals are required, not optional. Do not deliver text-only content sections or broken image boxes.
​Source Priority: First inspect the source paper. If it contains a unique figure, architecture diagram, chart, or experimental result image relevant to the section, extract and reuse that original figure.
​Environment-Aware Implementation (No Broken Placeholders):
​Local Python / .pptx / .pdf workflow: Extract original PDF figures directly (e.g., using PyMuPDF/fitz). When no original figure exists, generate clean academic diagrams/charts (e.g., with matplotlib or graphviz) saved as transparent PNGs.
​Web / HTML slides workflow: NEVER use external placeholder URLs (e.g., placehold.co, broken relative paths, or empty image boxes). Instead, build clean, crisp inline HTML/CSS or inline SVG vector diagrams and bar charts directly inside the slide so every visual renders reliably and exports cleanly.
​Transparency: Every generated image must have a transparent background (PNG with alpha channel) so it sits seamlessly on the pure white slide background without bounding boxes.
​Captions: Place a concise, academic caption directly beneath every image or diagram (center-aligned, 12-14 pt, black).
<!-- ... existing code ... -->