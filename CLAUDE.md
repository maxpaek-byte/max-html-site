# CLAUDE.md

This file provides guidance for AI assistants working on the **max-html-site** project.

## Project Overview

A static HTML website. The repository is in its initial state — structure and content are being built from scratch.

## Repository Structure

```
max-html-site/
├── CLAUDE.md          # AI assistant guidance (this file)
└── (files to be added)
```

As the project grows, expect a structure like:

```
max-html-site/
├── index.html         # Main entry point
├── css/               # Stylesheets
│   └── style.css
├── js/                # JavaScript files
│   └── main.js
├── images/            # Image assets
├── pages/             # Additional HTML pages
├── CLAUDE.md
└── README.md
```

## Tech Stack

- **HTML5** — semantic markup
- **CSS3** — styling (no preprocessor unless added later)
- **JavaScript** — vanilla JS (no framework unless added later)

## Development Workflow

### Local Development

Open `index.html` directly in a browser, or use any local HTTP server:

```bash
# Python
python3 -m http.server 8000

# Node.js (if npx available)
npx serve .
```

### Git Conventions

- **Branch naming**: feature branches use `claude/<description>` or descriptive names
- **Commit messages**: short imperative summary (e.g., "Add navigation bar", "Fix mobile layout")
- **Keep commits focused**: one logical change per commit

## Code Conventions

### HTML

- Use semantic elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`)
- Include `lang` attribute on `<html>`
- Always set `<meta charset="UTF-8">` and viewport meta tag
- Use lowercase tag and attribute names
- Quote all attribute values with double quotes

### CSS

- Use a mobile-first approach where applicable
- Prefer class selectors over ID selectors for styling
- Use consistent naming (kebab-case for class names)
- Group related properties together
- Avoid `!important` unless absolutely necessary

### JavaScript

- Use `const` and `let` (never `var`)
- Prefer `addEventListener` over inline event handlers
- Keep scripts at the end of `<body>` or use `defer` attribute
- No console.log statements in production code

## Key Guidelines for AI Assistants

1. **Read before modifying** — always read existing files before proposing changes
2. **Keep it simple** — this is a static HTML site; avoid unnecessary complexity
3. **No frameworks unless requested** — do not introduce build tools, bundlers, or frameworks without explicit request
4. **Accessibility matters** — use alt text on images, proper heading hierarchy, ARIA attributes where needed
5. **Responsive design** — ensure pages work on mobile and desktop
6. **Valid markup** — produce W3C-valid HTML
7. **Minimal changes** — only modify what is directly requested; do not refactor surrounding code unprompted
