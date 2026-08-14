# Varsha M — Personal Portfolio

A single-page personal portfolio site: About, Skills, Experience, Projects,
Achievements & Certifications, and Contact — built as plain HTML/CSS/JS
(no build step, no framework, no dependencies).

## What it is

- **Audience:** optimized for a recruiter skimming in ~30 seconds — hero with
  resume/contact links visible immediately, everything else scannable in
  cards and tags rather than long paragraphs.
- **Content source:** pulled from `resume july 2026.pdf` in this folder, kept
  in sync as the resume changes.
- **Look & feel:** light theme, gradient accents, a scrolling tech marquee,
  scroll-reveal animations, animated stat counters, and mouse-tilt project
  cards — meant to be a little fun to look at, not just a static page.

## Files

```
index.html    Page structure and content
style.css     All styling (light theme, layout, animations)
script.js     Typewriter effect, scroll reveals, counters, card tilt
README.md     This file
prompts.md    Prompt journal for how this project was built with AI
```

## Run it locally

No build tools or installs required. Pick one:

**Option A — just open it**
Double-click `index.html`, or open it directly in a browser
(`file:///.../portfolio/index.html`).

**Option B — serve it (recommended, avoids any local file-access quirks)**

```powershell
# from the portfolio folder
python -m http.server 8000
```

Then visit `http://localhost:8000` in a browser.

## Updating content

- **Resume changes** → update the relevant section in `index.html` directly
  (About flow cards, Skills tags, Experience timeline, Project cards,
  Achievements grid, Contact links).
- **New project** → duplicate a `.project-card` block in the Projects
  section; link a public GitHub repo if you have one, otherwise use the
  `🔒 Private repo` badge pattern already used for in-progress/private work.
- **Colors/theme** → all theme tokens are CSS variables at the top of
  `style.css` under `:root`.
