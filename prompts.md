# Prompt Journal

A log of the prompts used to build this portfolio with Claude, what happened
in response, and what I'd do differently next time.

---

### 1. Initial build

**Prompt:**
> Build a single-page personal portfolio — about, skills, projects, contact —
> in HTML and CSS or a simple framework using resume pdf in this folder. Who
> is it for — a recruiter skimming for thirty seconds, or someone reading
> properly. Make it creative and fun to watch.

**What happened:**
Claude read `resume july 2026.pdf` directly, asked one clarifying question
(recruiter-skim vs. full-read audience) before building, then generated
`index.html` / `style.css` / `script.js` from scratch — dark theme, hero
with typewriter role text and animated stat counters, skill tag grid,
experience timeline, tilting project cards, and a contact grid. No framework,
just vanilla HTML/CSS/JS so it needs zero build tooling.

**What I'd change:**
The audience question was worth asking, but I'd also ask up front whether I
wanted dark or light theme instead of assuming — I ended up asking for a
theme swap two iterations later, which meant re-touching a lot of color
values that could've been set once.

---

### 2. Adding real, current work

**Prompt:**
> im not mainly doing mendix in rapiddata technologies, along with that im
> building full stack applications through ai tools like claude code, im
> also familiar with python, ive been building machine learning projects
> like: [Intelligent Customer Support Platform] and [Machine Health
> Prediction README pasted in full]... shorten it for the application.

**What happened:**
Claude corrected the RapidData description (AI-assisted full-stack + Mendix,
not Mendix-only), added Python/FastAPI/PostgreSQL/TensorFlow/SHAP/Docker to
the skills grid, and condensed a long, technical project README (setup
commands, per-model metrics, Docker instructions, module layout) down to a
single one-line project-card summary plus a tech-tag list.

**What I'd change:**
The compression from README to card copy was a judgment call about which
detail mattered most (ensemble + explainability + deployment) — I'd want to
sanity-check that trade-off with a live preview at the time rather than only
text, since a recruiter card and a technical README optimize for very
different things.

---

### 3. GitHub links, "why is there empty space," and a missing achievement

**Prompt:**
> in the projects i have listed, i mentioned github link, link the project
> and the corresponding github for that project, also can u suggest
> something to be creative, and why is the content not filling up the whole
> ui, also mention landed internship via hackathon at Infynd Solutions.

**What happened:**
Claude checked the public GitHub account for real repos before linking
anything (found only 2 of 5 projects were public), asked which fallback was
preferred for the private ones rather than guessing a URL, then: linked the
2 public repos, added a "🔒 Private repo" badge for the rest, diagnosed the
empty-space issue as *too little real content for the column width* (not a
CSS bug), and fixed it by adding a whole missing Achievements &
Certifications section — which is also where the Infynd Solutions hackathon
detail landed. Also added a scrolling tech marquee for the "creative" ask.

**What I'd change:**
Nothing structurally — checking GitHub before linking (instead of guessing a
repo URL) and treating "empty space" as a content problem rather than a
layout problem were both the right calls. I would have front-loaded the
Achievements section in the very first build, since it was already present
in the resume and got missed.

---

### 4. Making About scannable + theme swap

**Prompt:**
> about has a huge paragraph thats long to read, make it view in such a way,
> thats interesting, modular and graph the intro, the content is fine, the
> way its presented it boring in about, also make it light theme, not black
> theme.

**What happened:**
Claude replaced the single About paragraph with a short 2-line intro plus a
4-node horizontal "flow" (Now → Also building → Before that → How I think),
each a small card with an icon/label/1-2 line description, connected with
arrows (rotating to a vertical stack on mobile). Separately, it rewrote the
CSS color palette from dark to light theme, catching and fixing spots that
had assumed a dark background (hero name gradient using white, nav blur
tint, grain texture, ghost-button backgrounds).

**What I'd change:**
This is the theme change I'd have asked about in prompt #1 — reworking an
entire palette after the fact means re-auditing every place a color was
hardcoded rather than tokenized. I'd also want to visually verify the
flow-graph on a live screenshot rather than by reading the CSS, since
"interesting and modular" is a visual judgment I can't fully confirm from
markup alone in this session.

---

### 5. Documentation pass

**Prompt:**
> create 2 md files - Documentation README explaining what it is and how to
> run it locally; Prompt journal prompts.md with at least five entries: what
> you asked, what happened, what you would change.

**What happened:**
Claude added `README.md` (what the site is, file layout, how to run it
locally with two options, how to update content) and this file,
reconstructing the prompt history from the actual conversation rather than
inventing generic entries.

**What I'd change:**
Keep this file updated as new prompts come in — a journal is only useful if
it's maintained alongside the code, not written once at the end.
