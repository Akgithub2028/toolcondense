# Deploy the documentation site

The docs use [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/). The deployment address is [akgithub2028.github.io/toolcondense](https://akgithub2028.github.io/toolcondense/).

## Preview the site

From the repository root, install the documentation requirements in your virtual environment.

```bash
python -m pip install -r requirements-docs.txt
python -m mkdocs serve
```

The preview is available at `http://127.0.0.1:8000/`. Run `python -m mkdocs build --strict` to check links and navigation and generate the static site in `site/`.

## Publish with GitHub Actions

1. Open the repository’s **Settings → Pages** and choose **GitHub Actions** as the source.
2. Push documentation changes to `main` or run the **Documentation** workflow manually from the Actions tab.
3. Open the deployment URL in the workflow’s `github-pages` environment.

The workflow checks documentation pull requests and deploys successful builds from `main`. Navigation lives in `mkdocs.yml`, content in `docs/`, and the theme overrides in `docs/stylesheets/toolcondense.css`. [GitHub Pages publishing sources](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
