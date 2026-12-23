# Portfolio UI/UX Notes

A walkthrough of the interface: the visual style, the sections, and the small
interactions that make it feel alive. `app.py` serves these pages; this document
is only about what the visitor sees and touches.

---

## 1. Design direction

Editorial, warm, and a little technical. The look is built on a **paper-and-graphite**
contrast with a single **copper** accent, sharp corners (6px radius), generous
whitespace, and a mono label style that reads like a design spec. It feels more
like a printed portfolio than a generic template: big display type, numbered
section eyebrows (`01 — ABOUT`), and alternating light/dark bands that pace the
scroll.

The page is a **full-screen vertical slider**. Visitors move between sections with
the mouse wheel, drag, or the keyboard, rather than a normal free scroll.

---

## 2. Design tokens

### Colour palette

| Token | Hex | Use |
|---|---|---|
| Paper | `#f3f1ec` | Light section background, body |
| Paper dim | `#e7e4dc` | Card borders on light |
| Graphite | `#1b1e22` | Dark sections, nav, hero |
| Graphite 2 / 3 | `#24282d` / `#2e333a` | Layered dark surfaces |
| Steel | `#8b98a4` | Muted body copy on dark |
| Steel light | `#c7d0d8` | Nav links, secondary text |
| Copper | `#c4692e` | Accent on light sections |
| Copper bright | `#e08540` | Accent on dark, hover, highlights |
| Ink | `#1b1e22` | Body text on light |

### Typography

| Role | Font | Notes |
|---|---|---|
| Display / headings | **Archivo** (600–800) | Name, section titles, stats |
| Body | **Inter** (400–700) | Paragraphs, nav, form labels |
| Labels / mono | **IBM Plex Mono** (400–500) | Eyebrows, kicker, intro tag, timestamps |

Key type moves:
- Fluid display sizes with `clamp()` (hero name goes up to `6.5rem`).
- Tight tracking on headings (`-0.03em` to `-0.06em`) for a poster feel.
- `<em>` inside titles is used as a **colour accent**, not italics.

### Layout & motion tokens

- `--radius: 6px`, `--max-w: 1080px`, narrow reading column `760px`.
- `--ease-out` for arrivals, `--ease-spring` for playful hovers.
- Reveal-on-scroll: elements start `translateY(34px)` + transparent and settle in.

---

## 3. Shell & global UI

### Intro overlay
A brief full-screen title card on load: `SA` monogram, name, role, a copper
loading bar, and `PORTFOLIO · 2026`. It wipes upward, then the hero and nav
animate in with staggered timing. Hidden from screen readers.

### Fixed navigation
- Logo `S.` on the left (copper dot).
- Icon + label links: About, Skills, Experience, Projects, AI, Guestbook, Contact.
- Right side: **Sign in** (or **Dashboard** when logged in).
- Dark, blurred (`backdrop-filter`), with a hairline bottom border.

### Scroll progress
A thin vertical bar on the right edge tracks position through the page.

### Offline overlay
If the network drops, a radar-style overlay appears: rings, a sweeping beam, a
wifi icon, `CONNECTION LOST`, and a live status line. It clears automatically
when the connection returns.

### AI chat widget
- Floating robot button (a hand-drawn SVG robot with blinking eyes and a typing
  bubble) in the corner.
- Opens a chat panel titled **Ask Sushant's portfolio**, with suggested chips,
  bot/user bubbles, typing dots, and a text input.
- Answers come from the portfolio's own knowledge base, so it stays on-topic.

---

## 4. Sections

### Hero
Full-viewport dark opener.
- Kicker `WELCOME TO MY PORTFOLIO`.
- Huge name `Sushant Athavale` with the surname in copper.
- **Typing role line** that cycles titles, with a blinking copper caret.
- Short intro paragraph and two CTAs: **View my work** (solid copper) and
  **Get in touch** (outline).
- Three stats: days learning, core technologies, and `∞` curiosity, with
  count-up numbers.
- Diagonal hairline grid + soft copper/steel glows in the background.
- A down-arrow scroll cue.

### About (`01`)
Light section. Three cards in a responsive grid:
- **Who I am**, **What I do**, **Currently**.
- White cards with paper-dim borders and a short, human paragraph each.

### Skills (`02`)
Dark section. A simple ordered list of daily tools: Python, Flask, JavaScript,
HTML, CSS, SQLite, REST APIs, Git & GitHub. Each item reveals in sequence.

### Experience (`03`)
Light section. A vertical **timeline** with a line and dots:
- Work entry (Graduate Trainee Engineer) tagged `Work`.
- Education entry (B.E. Computer Science) tagged `Education`.
- Each has a title, place, and one-line description.

### Projects (`04`)
Dark section. A grid of clickable project cards, each with:
- A number (`01`–`07`), a corner arrow, title, description, and **View Project →**.
- Hover lifts the card and reveals a copper top edge and a moving arrow.
- Mix of personal, work, and open-source projects (AD Skipper, Caspro DocAI,
  Remittance System, Auto Email, Face Detection, Bus Pass, Personal Site).

### AI (`05`)
Light section. A grid of AI tools the owner uses (ChatGPT, Claude, Gemini,
Copilot, Perplexity, Midjourney, DeepSeek, Antigravity, OpenCode, Cursor, Codex,
Pieces, Omniroute Gateway). Each card has a two-letter monogram badge, a name,
and a one-line description.

### Guestbook (`06`)
Dark, narrow column.
- Intro line, then a form: name field, note textarea, live status message, and a
  **Sign the guestbook** button with a paper-plane icon.
- A hidden honeypot field traps bots without bothering humans.
- Below it, a feed of recent notes, each with an avatar initial, name, IST
  timestamp, and message. New notes animate in.
- Empty state: *"No notes yet — be the first to sign!"*

### Contact (`07`)
Light, narrow column.
- Intro line and three contact links with icons: GitHub, Instagram, email.
- A **dotted world map** canvas marking Kolhapur, with:
  - A pulsing "live" dot and the location line.
  - Coordinates `16.70°N · 74.24°E`.
  - A live **IST clock**.
  - A toast that names a country when you hover the map.

### Footer
Closing line: `© 2026 Sushant Athavale — Built with Flask, HTML, CSS & a lot of chai.`
Plus a hint: *"Drag with your mouse or use the wheel to move up & down."*

---

## 5. Other pages

- **Login** – simple sign-in form with user ID, password, and a "remember me"
  option; errors come back inline.
- **Dashboard / Profile** – private, signed-in views; consistent with the site's
  type and colour system.
- **404** – a themed "drifted off the map" page with a dotted-map animation, so
  even a missing page feels intentional.

---

## 6. Motion & micro-interactions

- Staggered hero entrance after the intro lifts.
- Scroll-reveal on nearly every block (fade + rise).
- Typing role line and blinking caret.
- Count-up number tickers.
- Project card lift, copper edge, and arrow glide on hover.
- Guestbook notes sliding in when posted.
- Chat robot: blinking eyes, thinking dots, sleep state.
- Live map clock and country toast.
- All of it respects `prefers-reduced-motion` (animations are turned off).

---

## 7. Accessibility

- Semantic landmarks: `header`, `nav`, `main`, `section`, `footer`.
- `aria-label`s on nav, icon-only buttons, and decorative SVGs marked
  `aria-hidden`.
- Screen-reader-only text for the animated hero role, so assistive tech reads a
  stable label instead of the typing animation.
- Visible focus styles on interactive chat controls.
- Live regions (`role="status"`, `aria-live`) for guestbook status, map toast,
  and chat messages.
- Honest `alt`/`aria-hidden` handling for purely decorative visuals.
- Reduced-motion support throughout.

---

## 8. Responsive behaviour

- Fluid type and spacing via `clamp()` at every size.
- Grids collapse from multi-column to single column (`auto-fit` + `minmax`).
- Breakpoints tuned at ~760px, ~520px, ~480px, plus landscape-short and
  touch/coarse-pointer cases (bigger tap targets, compact chat panel).
- The guestbook form stacks its footer and goes full-width on phones.

---

## 9. UX flow at a glance

1. **Intro card** → **Hero** (identity, role, CTAs, stats).
2. Scroll through **About → Skills → Experience → Projects → AI** to learn the story.
3. **Guestbook** to interact and leave a note.
4. **Contact** to reach out, with location context.
5. The **AI chat** and **Sign in** are available from anywhere as side paths.

---

*Interface files: `templates/portfolio.html`, `static/css/portfolio.css`,
`static/js/*` (hero typing, number ticker, guestbook, chat, contact map,
offline watch, live reload).*
