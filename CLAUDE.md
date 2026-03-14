# Econ Random Paper Title Generator

## What this is
A single-page static website that generates random (funny) economics paper titles. Styled as a parody vintage academic journal called "The Quarterly Journal of Questionable Economics."

## Deployment

This should be deployed as a **GitHub Pages** site.

### Steps
1. Create a new public GitHub repo called `econ-title-generator`
2. Push the contents of this folder (including `index.html`) to the `main` branch
3. Enable GitHub Pages: go to Settings > Pages > Source: Deploy from branch > Branch: `main`, folder: `/ (root)`
4. The site will be live at `https://<username>.github.io/econ-title-generator/`

### File structure
```
/
├── CLAUDE.md        # This file
├── index.html       # The entire site (single self-contained file, no dependencies)
```

## Tech details
- Pure HTML/CSS/JS, no build step, no dependencies
- Fonts loaded from Google Fonts (Crimson Pro, DM Mono, Playfair Display)
- Everything is in one file - styles, scripts, word banks, generation logic
- Press Space or click the button to generate titles
- Titles are generated client-side from combinatorial word banks and 15 structural patterns

## If you want to modify
- Word banks (X variables, Y outcomes, Z contexts, methods, etc.) are arrays at the top of the `<script>` block
- Title patterns are in the `patterns` array - each is a function returning a string
- Styling uses CSS custom properties defined in `:root`
