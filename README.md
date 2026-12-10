# Indigo Wiki

A collaborative knowledge base built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and hosted on GitHub Pages.

## Local Development (Fedora / Linux)

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Open `http://127.0.0.1:8000` in your browser.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to submit a Pull Request.

## Deployment

Pushes to `main` automatically build and deploy to GitHub Pages via `.github/workflows/ci.yml`.
Pull Requests are automatically checked with `mkdocs build --strict`.
