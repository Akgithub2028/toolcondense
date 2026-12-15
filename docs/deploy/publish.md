# Publish the Python package

A single PyPI distribution contains the `toolcondense` import package and the `toolcondense` CLI. The optional MCP server and integrations install from the same distribution through extras.

## Choose a name and version

Confirm that you can publish under [the ToolCondense project name](https://pypi.org/project/toolcondense/). The checkout currently declares version `0.3.3` in `pyproject.toml` and exports it from `toolcondense/__init__.py`. Set both to the release version before building. The Git tag is independent of the Python package version. Use a fresh artifact directory for each build to avoid uploading files from an older release.

## Build and check

Use a clean checkout of the revision you want to release.

```bash
python -m pip install --upgrade build twine
python -m build --outdir release-dist
python -m twine check release-dist/*
```

## Test the upload

Set up a TestPyPI account and token, then upload the checked wheel and source distribution. Use `__token__` as the username and enter the token when prompted.

```bash
python -m twine upload --repository testpypi release-dist/*
```

In a fresh virtual environment, install the version you uploaded. Here the example version is `0.3.3`.

```bash
python -m pip install --index-url https://test.pypi.org/simple/ --no-deps toolcondense==0.3.3
toolcondense version
toolcondense demo
```

## Publish to PyPI

Use your separate PyPI token for the public upload.

```bash
python -m twine upload release-dist/*
```

After upload succeeds, users can install the Python library and CLI with `python -m pip install toolcondense`. For future releases from GitHub Actions, configure [PyPI Trusted Publishing](https://docs.pypi.org/trusted-publishers/) so the release job can authenticate without a stored API token. [Python Packaging User Guide](https://packaging.python.org/en/latest/tutorials/packaging-projects/)
