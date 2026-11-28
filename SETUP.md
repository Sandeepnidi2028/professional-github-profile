# Setup (about an hour)

1. Create a **public** GitHub repo named exactly your username (e.g. `yourname/yourname`).
2. Install tools: `pip install -r requirements-local.txt` (and `pip install -r scripts/requirements.txt`).
3. **Portrait**: `python scripts/make_ascii_svg.py your-photo.jpg avi-ascii.svg`
   - Use a clear, well-lit head-and-shoulders photo. Add `--static` to preview the final frame.
   - Tune CONTRAST / GAMMA / SAT / CROP at the top of the script until your face reads well.
   - Want black and white? Set `COLOR = False`.
4. **Wordmark**: edit `LINES` in `scripts/make_wordmark_svg.py` (2 short lines, CAPS, e.g. ["ALEX", "SMITH"]), then
   `python scripts/make_wordmark_svg.py --mode rock --out wordmark.svg`
5. **Contribution graph**: `python scripts/generate_streak_svg.py YOUR-USERNAME contrib-heatmap.svg`
6. **README**: replace every `[bracket]` and `YOUR-...` placeholder in `README.md`.
7. **Automation**: keep `.github/workflows/update-profile-art.yml`. After pushing, go to
   Settings -> Actions -> General -> Workflow permissions -> **Read and write**, then
   Actions tab -> "Update profile art" -> Run workflow.
8. **Push**:
   git init && git add . && git commit -m "Animated profile README" && git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.git && git push -u origin main

The included SVGs are placeholders (YOUR NAME + silhouette + empty graph) until you run steps 3-5.
