# Free AI Trial Room

A free virtual try-on web app: upload a photo of yourself and a clothing item, and AI shows you wearing it.

## Features
- Upload or drag-and-drop your photo and a garment photo
- Choose the clothing type: full dress/gown, top, or bottom
- Four free open-source AI models (via Hugging Face Spaces):
  - **FitDiT** (default) – most accurate fit, handles dresses, tops and bottoms
  - **Leffa** – handles all clothing types, good backup
  - **IDM-VTON** and its mirror – tops only
- Before/after comparison slider
- Download the result
- Session history of your try-ons
- Optional Hugging Face token for higher free limits (stored only in your browser)

## Run it
No install or build needed. Either:
- Double-click `index.html` to open it in your browser, or
- Serve the folder: `npx serve .` (or `python -m http.server`) and open the shown URL.

To put it online for free, enable **GitHub Pages** on this repo (Settings → Pages → deploy from `main` branch, root folder).

## Tips for good results
- Your photo: front-facing, good lighting, arms not covering your body.
- For dresses and gowns: a full-body standing photo (head to feet), and pick "Full dress" as the clothing type.
- Clothing photo: a clean product shot or flat-lay on a plain background.

## Notes
Public Hugging Face Spaces are shared and free, so they can be slow, asleep or rate-limited.
If one model fails, switch to the other in **Settings**, or add a free token from
https://huggingface.co/settings/tokens.
