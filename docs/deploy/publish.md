# Publish the Python package

[ToolCondense is published on PyPI](https://pypi.org/project/toolcondense/). A single distribution contains the `toolcondense` import package and CLI. The optional MCP server and integrations install from the same distribution through extras.

## Prepare a release

Set the new package version in `pyproject.toml` and `toolcondense/__init__.py` before building. If the release is also advertised through the MCP manifest, update its server and package versions in `server.json`. The Git tag is independent of the Python package version.

## Build and check

Use a clean checkout of the revision you want to release.

```bash
python -m pip install --upgrade build twine
python -m build --outdir release-dist
python -m twine check --strict release-dist/*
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

## Publish from GitHub Actions

The [Publish to PyPI workflow](https://github.com/Akgithub2028/toolcondense/actions/workflows/publish.yml) builds and tests the distributions. Run it from `main` with **Upload the checked distributions to PyPI** enabled to publish through the configured `pypi` environment. Leave the setting off for a build-only run. [PyPI Trusted Publishing](https://docs.pypi.org/trusted-publishers/)

## Verify the public release

Confirm that the wheel and source distribution appear on [PyPI](https://pypi.org/project/toolcondense/), then install the version you published in a fresh virtual environment and run `toolcondense version` and `toolcondense demo`.
