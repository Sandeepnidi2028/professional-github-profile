Paste this into Claude (fill the [brackets]):

Build me an animated, COLORFUL GitHub profile README from scratch. Use Python 3 with pillow, numpy,
opencv-python, requests, beautifulsoup4.

MY DETAILS: username [username] (repo named exactly this, public); name [Full Name]; tagline
[Full Name] — [Title] · [Specialization] · [Passion]; wordmark text [FIRST] / [LAST]; photo [path];
links [LinkedIn / Kaggle / X / Instagram]; about [2-3 sentences]; skills [list]; experience [list];
projects [list]; certifications [list].

DO IN ORDER: (1) scripts/make_ascii_svg.py -> avi-ascii.svg 370x385: colored ASCII portrait with CLAHE,
unsharp mask, soft edge fade, ramp " .:-=+*#%@", per-character colors from the photo, rows typing in
via CSS. (2) scripts/make_wordmark_svg.py -> wordmark.svg 490x385: 3D block-letter ASCII, gradient
letters, rocking animation. (3) scripts/generate_streak_svg.py <user> contrib-heatmap.svg: scrape
github.com/users/<user>/contributions, animated GitHub-green graph. (4) README.md with portrait
(width 370) + wordmark (width 490) in a table, colorful shields.io badges, sections. (5) a daily
GitHub Action that refreshes the graph. (6) validate SVGs, preview, iterate, then commit and push.
RULES: don't invent achievements; self-contained SVGs only.
