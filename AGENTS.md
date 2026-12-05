# AGENTS.md

## Project Overview

Personal portfolio and blogging static site built with [Pelican](https://getpelican.com/) for `https://joserigel.github.io`.

- `content/` — Markdown articles and pages
- `theme/templates/` — Custom minimal HTML templates using Bootstrap 5 (CDN, dark mode default)
- `pelicanconf.py` — Local development configuration
- `publishconf.py` — Production build configuration
- `requirements.txt` — Pinned Python dependencies

## Code Style

- **Readability first**: Keep HTML, Jinja2, and Python code clean, simple, and easy to scan. Do not add unnecessary abstractions, frameworks, or boilerplate.
- **No unnecessarily long lines**: Keep lines concise (aim for ~80–100 characters).
- **Break long lines with indentation**: Whenever a line becomes too long—such as HTML elements with multiple attributes, long Jinja2 expressions, or Python calls—split it across multiple lines with clean, consistent indentation.

Example:

```html
<link
  href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css"
  rel="stylesheet"
  integrity="..."
  crossorigin="anonymous">
```

## Development Commands

```bash
# Activate virtual environment
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Build site
pelican content --delete-output-directory

# Preview locally with live reload
pelican --listen --autoreload

# Production build
pelican content -s publishconf.py
```
