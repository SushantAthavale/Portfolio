# Plan: Premium Portfolio Redesign

## Goal
One-page portfolio covering name, education, current work, skills, projects and contact, with a premium dark design, smooth scroll-driven feel, and zero dependencies (plain HTML/CSS + small vanilla JS, GitHub Pages compatible).

## Files
- `index.html` — semantic rewrite, no inline styles, no lorem ipsum
- `style.css` — full rewrite with tokens and responsive layout
- `plan.md` — this document
- `Images/` — untouched
- Inline `<script>` in `index.html` for nav, reveals, progress bar, active links

## Content
- **Hero**: Sushant Athavale · Graduate Trainee @ Caspro Metal Industries · Kolhapur, India · "SA" monogram avatar
- **About**: short professional intro
- **Experience**: Graduate Trainee, Caspro Metal Industries Pvt Ltd · Jul 2026 – Present
- **Education**: B.E. Computer Science & Engineering, D. Y. Patil Technical Campus, Talsande, Kolhapur · 2022–2025 · CGPA 7.21/10
- **Skills**: Python, HTML, CSS, SQL Server Express, SQLite
- **Projects**: Bus Pass, Face Detection, Auto Email, Remittance System, Caspro DocAI, AD Skipper (GitHub), Relay (GitHub)
- **AI Toolbox**: ChatGPT, Gemini, GitHub Copilot, DeepSeek, opencode, Cursor, Codex, Pieces, FreeLLM
- **Contact**: Kolhapur, GitHub, plus manual slots for Email and LinkedIn

## Manual provisions
- Email: search `ADD: email` in `index.html`, replace the placeholder card with a `mailto:` link
- LinkedIn: search `ADD: linkedin` in `index.html`
- Avatar: drop `Images/profile.png` and replace `.monogram` with an `<img>` in the hero
- Skills/projects: each item is a self-contained block; duplicate to add

## Design
- Tokens: layered near-black surfaces, refined blue accent, 1px low-opacity borders, soft glows
- System font stack, mono eyebrow labels, `clamp()` type scale
- Glass sticky navbar, hero layout with monogram, card grids, hover lifts
- Breakpoints at 720px and 1024px; mobile hamburger menu

## Interactions
- Smooth native scrolling, scroll progress bar
- IntersectionObserver fade-up reveals and active-section nav highlighting
- AI toolbox marquee
- All motion disabled under `prefers-reduced-motion`

## Verification
Serve locally over HTTP, check desktop and mobile widths, console errors, keyboard focus.
