# NEXUS — Moving Forward: Out-Migration Guide

A calm, supportive, and practical single-page decision-support tool for South African and Afrikaner refugees already living in the United States who are considering relocating to another state or city.

**Live site:** Open `index.html` in any modern browser, or deploy the folder to GitHub Pages.

## Features
- Uses the official NEXUS logo and patriotic US + South African flag color scheme
- Fully self-contained HTML + Tailwind CSS via CDN
- 4-phase interactive wizard with branching logic
- Persistent progress using cookies (return anytime)
- Large, friendly, accessible UI optimized for mobile
- Personalized readiness summary you can print or copy
- Practical resources, FAQ, and encouragement

## Getting Started

### Local use
Simply open `index.html` in Chrome, Firefox, or Safari.

Everything works offline after the first load (except the initial Tailwind CDN fetch).

### Deploy to GitHub Pages
1. Create a new repository (or use this one)
2. Put `index.html` + the `assets/` folder in the root (or `/docs`)
3. In repo Settings → Pages, choose "Deploy from a branch" → `main` / `docs`
4. Visit the published URL

Your users’ answers never leave their browser.

## Project Structure
```
index.html
assets/
  images/
    *.jpg               # generated family photos
    nexus-logo.png      # Place the official NEXUS logo here
README.md
```

## Updating Content
- All copy, questions, help text, and logic live inside `index.html` (search for the relevant section).
- To update gate help text or checklist items, edit the `gatesData` and `checklistItems` arrays in the script.
- Images can be replaced in `assets/images/`. Update the `src` attributes in the HTML as needed. For a true single-file version, you can base64 the images and inline them.

## Customization Tips
- Colors: controlled by Tailwind utility classes + a few custom emerald/amber accents.
- State is saved under `localStorage` key `outmigration_guide_v1`.
- To add a new gate: extend `gatesData` + the state object.

## Verification Checklist (for maintainers)
- All four phases work with realistic flows
- Answering “No” anywhere shows helpful, non-judgmental guidance
- Progress, checkboxes, and answers survive page refresh
- Mobile layout is clean and tap targets are large
- The “Generate Summary” produces useful personalized text
- Print view for the summary works

## Tone & Principles
This guide must always feel:
- Warm and hopeful
- Practical and direct
- Respectful of intelligence and difficult circumstances
- Non-judgmental (especially on “No” answers)

## Credits
Built following detailed UX and content requirements for a production-ready GitHub Pages experience.

Everything is private to the user. No data is collected or sent anywhere.
