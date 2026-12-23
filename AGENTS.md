# AGENTS.md

## Project

Static personal portfolio site: `index.html`, `style.css`, `Images/`. No build step, no dependencies. Open `index.html` directly to verify.

## Privacy rules (non-negotiable)

This is a public repo, but the repository content contains personal data (name, email, location, social links, education). Treat it as sensitive.

- Never send repo files, snippets, or personal data to external services: no web search, web fetch, MCP tools, gists, pastebins, or third-party APIs — unless the user explicitly asks and confirms exactly what is being sent.
- Never echo, log, print, or copy personal details (email address, location, social URLs, phone) into terminal output, commit messages, PR/issue text, or files outside the repo. Reference them by line number instead.
- Never upload the repo, push to new remotes, publish branches, create releases, or enable GitHub Pages/Actions on the user's behalf unless explicitly requested to that exact action.
- Never commit secrets, tokens, API keys, or `.env` files. Never write personal data to temp files, logs, caches, or `.git` config.
- Do not strip personal data from `index.html` without being asked; it is intended to be visible on the rendered site. Keep it out of everything else.
- When generating placeholder or test content, never use the user's real personal data as filler.

## Working rules

- No frameworks, no build tooling, no new dependencies unless the user asks.
- Keep edits clean: no inline styles, no dead/commented-out code, no lorem ipsum.
- Verify changes by opening the page in a browser (desktop + narrow width), checking console errors.
- Do not commit or push unless the user explicitly asks.
