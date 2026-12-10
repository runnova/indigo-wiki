# Contributing to Indigo Wiki

Contributions are welcome! Anyone can add or improve documentation by opening a Pull Request.

## How to Contribute

1. **Fork** the repository on GitHub (`runnova/indigo-wiki`).
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/<your-username>/indigo-wiki.git
   cd indigo-wiki
   ```
3. **Set up the local environment**:
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
4. **Create a branch** for your changes:
   ```bash
   git checkout -b docs/my-topic
   ```
5. **Edit or add Markdown files** under `docs/`:
   - If you add a new page, add it to `nav:` in `mkdocs.yml`.
   - Add relevant `tags:` in the YAML frontmatter of your page.
   - Place images in `docs/images/`.
6. **Preview locally**:
   ```bash
   mkdocs serve
   ```
   Open `http://127.0.0.1:8000` in your browser.
7. **Verify the build**:
   ```bash
   mkdocs build --strict
   ```
8. **Commit and push** your branch, then open a **Pull Request** against `main`.
